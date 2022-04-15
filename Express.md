【Express入門】Node.jsでWebアプリケーションの作り方を１から学ぼう！
https://www.youtube.com/watch?v=Zk7tpzaKv0U

app.getの第二引数にmyloggerを設定するとルートディレクトリだけに適用できる。

`const express = require("express");
const app = express();
const userRouter = require("./routes/user");

const PORT = 3000;

// app.use(mylogger);
// app.use(express.static("public"));
app.set("view engine", "ejs");

app.get("/", mylogger, (req, res) => {
	// console.log("hello express");
	// res.send("<h1>こんにちは</h1>");
	// res.sendStatus(404);
	// res.status(500).send("エラーです");
	// res.status(500).json({msg: "エラー"});
	res.render("index", {text: "NodejsとExpress"});
});

//ルーティング
app.use("/user", userRouter);

// ミドルウェア
function mylogger(req, res, next) {
	console.log(req.originalUrl);
  next();
}

app.listen(PORT, () => console.log("サーバーが起動しました"));
`