これまでGit Flowに近い方針だったが、いつまでもdevelopに引きこもってしまう傾向があった。
masterをそこそこ頻繁に更新できるように、GitHub Flowに近い形にしよう。

* 作業する場合は、まずトピックブランチ(Issue番号_簡単な説明)を作成する
* 作業完了したら、GitHubにプッシュして、masterブランチに対してプルリクエストを行う
* 問題なければ、マージする
    * 原則として、「Rebase and merge」（ほとんど個人開発の一本道のため）
    * 競合が起きた場合は、「Create a merge commit」
    * 試行錯誤のコミットが増え過ぎた場合は、「Squash and merge」
