いちばん大事だと思ったこと：guard let の使い方

なぜ大事だと思ったか（自分の言葉で）：データが存在しない場合に、早めに処理を終了できるから。

短いコードの例：guard let score = scoreOf[name] else {
    return "名簿にありません"
}

