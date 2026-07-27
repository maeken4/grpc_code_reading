# gRPCコードリーディング
grpc-pythonの簡単なサンプルコードの場合に、中身を読んでシステムコールまでさかのぼる。

## gRPCの概要

### protobuf
googleが開発したバイナリーデータフォーマット。フィールド名などを含めない節約志向。インターフェイス定義言語(IDL) + バイナリーとして送る形式までセットでサポートしている。

### HTTP2
一本のTCP接続の中で複数の(何千もの)ストリームを並行に流すことができる。

### チャネル
論理的な通信路。

### ロードバランシング 
...



## helloworldのサンプル
サービスを定義。
### helloworld.proto
```
syntax = "proto3";

option java_multiple_files = true;
option java_package = "io.grpc.examples.helloworld";
option java_outer_classname = "HelloWorldProto";
option objc_class_prefix = "HLW";

package helloworld;

// The greeting service definition.
service Greeter {
  // Sends a greeting
  rpc SayHello (HelloRequest) returns (HelloReply) {}
}

// The request message containing the user's name.
message HelloRequest {
  string name = 1;
}

// The response message containing the greetings
message HelloReply {
  string message = 1;
}
```

### サーバー側
```py
"""The Python implementation of the GRPC helloworld.Greeter server."""

from concurrent import futures
import logging

import grpc
import helloworld_pb2
import helloworld_pb2_grpc

# ここに実装を埋める
class Greeter(helloworld_pb2_grpc.GreeterServicer):
    def SayHello(self, request, context):
        return helloworld_pb2.HelloReply(message="Hello, %s!" % request.name)

    def SayHelloAgain(self, request, context):
        return helloworld_pb2.HelloReply(message=f"Hello again, {request.name}!")


def serve():
    port = "50051"
    server = grpc.server(futures.ThreadPoolExecutor(max_workers=10))
    helloworld_pb2_grpc.add_GreeterServicer_to_server(Greeter(), server)
    server.add_insecure_port("[::]:" + port)
    server.start()
    print("Server started, listening on " + port)
    server.wait_for_termination()
```

### クライアント側
```py
"""The Python implementation of the GRPC helloworld.Greeter client."""

import logging

import grpc
import helloworld_pb2
import helloworld_pb2_grpc

def run():
    print("Will try to greet world ...")
    with grpc.insecure_channel("localhost:50051") as channel:
        stub = helloworld_pb2_grpc.GreeterStub(channel)
        response = stub.SayHello(helloworld_pb2.HelloRequest(name="you"))
    print("Greeter client received: " + response.message)


if __name__ == "__main__":
    logging.basicConfig()
    run()

```

## 内部構造
Pythonのライブラリとしての基本機能はは`src/python/grpcio`にまとまっている。内部では`Cython`を使っており、cpp-coreライブラリをラップする形式になっている。(`src/core`)

cythonをビルドすると、.soファイルが生成される(はず)。実際に配布されるpythonのgrpcライブラリを見ると.soファイルが含まれていることがわかる。

![alt text](image.png)

pyiファイル：スタブファイルのこと。型情報とかを補完してくれるらしい


unary/unary
unary/stream
stream/unary
stream/stream

の4パターンがある。

Python grpc.Channel

 ↓ Cython cygrpc.Channel

 ↓ gRPC Core channel

 ↓ ClientChannel

 ↓ resolver / load balancer / subchannel

 ↓ transport

 ↓ HTTP/2 connection

 ↓ TCP socket

### clientの流れ
クライアントは、grpc.insecure_channel()でチャネルを作成し、Stub経由でRPCを呼び出す。
1. stubが作られるときに、protobufなどのserialize/desirialize関数が登録される。
2. UnaryUnaryMultiCallableがクラス変数として定義される( sayHelloは_channel.pyの_UnaryUnaryMultiCallableクラス。)
3. こいつを__call__すると、なんやかんや_blocking -> cygrpc/channel.pyx.pxiの_segregated_callにいく
4. 内部で_callに行き、呼び出し状態を初期化し、RPC 実行の準備を行う。(`_prepare`)
5. _operate -> grpc_call_start_batchを呼び出してc-coreに行く。
6. core/lib/surface/call.cc -> grpc_call_start_batch()をwith nogil(Global Interpretor Lock)で呼び出す。
7. ここまで作られているChannel(ClientChannel??)->StartBatchに行く。(この前後でChannelの継承関係が追えず、自信なし…)
8. core/client_call/client_call.cc -> ClientCall.StartBatch -> CommitBatchを呼び出す。
9. CommitBatchでは各`grpc_op`をフィルターチェーンに流し、その中で名前解決がされていなかったらresolverを呼び、接続が確立していない場合`connect`する処理に進むはず…




### サーバー側の流れ
HTTP サーバーとしては、概ね `socket` → `bind` → `listen` → `accept` の順で接続を受け付けるはず。。。

gRPC では HTTP/2 接続上で RPC を処理するため、`accept` 後は HTTP/2 のフレームを読み取り、リクエストされた RPC メソッドを特定してハンドラを実行する流れになるはず。

Python 側では、`server.start()` が `_start(server.serverstate)` を呼び出している。
1. `_Server.start()` (`grpc/_server.py`) が `_start(self._state)` を呼ぶ。
2. `_start()` は `state.server.start()` を呼ぶ。`state.server` は Python で直接実装されたサーバーではなく、`cygrpc.Server` のインスタンス。
3. `cygrpc.Server.start()` は Cython で実装されており、 `CompletionQueue` を作成・登録する。
4. 続いて `self.is_started = True` とし、`with nogil:` に入る。ここから Python の GIL を解放して C/C++ 側の処理を呼べる。
5. Cython の `grpc_server_start(self.c_server)` 呼び出しで C-core の `grpc_server_start()` に入る。



## その他repositoryのコードを読んだメモ

- annotation coment 

    https://qiita.com/taka-kawa/items/673716d77795c937d422
    | 記法 | 意味 |
    | --- | --- |
    | `TODO:` | あとで追加・修正すべき機能がある。 |
    | `FIXME:` | 既知の不具合があるコード。修正が必要。 |
    | `HACK:` | あまりきれいではないコード。リファクタリングが必要。 |
    | `XXX:` | 危険。動くが、なぜ動くのかわからない。 |
    | `REVIEW:` | 意図したとおりに動くか、見直す必要がある。 |
    | `OPTIMIZE:` | 無駄が多く、ボトルネックになっている。 |
    | `CHANGED:` | コードをどのように変更したか。 |
    | `NOTE:` | なぜこのようになったのかという情報を残す。 |
    | `WARNING:` | 注意が必要。 |



- n.b. Nota bene よく注意せよ
- 前までは`GEMINI.md`がちょこちょこ置いてあったけどいつの間にかなくなった？
- 継承があるとコードが追えなくなる…
