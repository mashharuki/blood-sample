# blood-sample

Blood言語の検証用リポジトリ。`hello/` に `pkg/ui` と `ui.app` を使ったデスクトップ UI サンプルがあります。

## はじめ方

```bash
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
cd hello
blood check
blood test
blood run
```

## 参考文献
- [公式サイト](https://blood-lang.org/#ui)
- [GitHubリポジトリ](https://github.com/anomalyco/blood)