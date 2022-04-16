【Express入門】Node.jsでWebアプリケーションの作り方を１から学ぼう！
https://www.youtube.com/watch?v=Zk7tpzaKv0U

app.getの第二引数にmyloggerを設定すると、下の例ではルートディレクトリだけにミドルウェアを適用できる。
7行目でmyloggerを設定すると全てのページに適用される。

<img width="613" alt="Screen Shot 2022-04-16 at 0 18 39" src="https://user-images.githubusercontent.com/35888224/163588610-e6820a48-40dd-439b-a310-7dcb5385d67e.png">


https://postd.cc/setting-up-a-node-js-cluster/

Clusterモジュールを使った作業
アプリケーションのクラスタリングは、特に Express プロジェクトのようなwebサーバコードでは、極めて簡単です。下記のとおりに書くだけです。

var cluster = require('cluster');  
var express = require('express');  
var numCPUs = require('os').cpus().length;

if (cluster.isMaster) {  
    for (var i = 0; i < numCPUs; i++) {
        // Create a worker
        cluster.fork();
    }
} else {
    // Workers share the TCP connection in this server
    var app = express();

    app.get('/', function (req, res) {
        res.send('Hello World!');
    });

    // All workers use this port
    app.listen(8080);
}
このコードの機能は、マスターコードとワーカコードの2つの部分に分けられます。この分岐は、if文（ if (cluster.isMaster) {...} ）で行われます。ここでのマスターの唯一の目的はワーカを全て作成すること（作成されるワーカの数は、利用可能なCPUの数に基づきます）で、ワーカはExpressサーバの別々のインスタンスを実行する責任を負います。