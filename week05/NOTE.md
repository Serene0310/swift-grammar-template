いちばん大事だと思ったこと： enum と switch の使い方。

なぜ大事だと思ったか（自分の言葉で）：enum で選択肢を作り、switch で選択肢ごとに処理を分けることができるからです。

短いコードの例：
enum Signal {
    case red
    case yellow
    case green
}
let signal = Signal.green
print(signal)    //green
switch signal {
case .red: print("止まれ")
case .yellow: print("注意")
case .green: print("進め")    //進め
}

