基本的なコマンドを記述する。

* ブランチを作成する  
  `git branch $new_branch_name` 

* ブランチを作成して切り替える  
  `git checkout -b $new_branch_name`

* ブランチを切り替える  
  `git checkout $branch_name`

* ブランチを削除する  
  `git branch -d $branch_name`

* ワーキングファイルをインデックス(ステージング)に移す  
  `git add $file_path`

* インデックス(ステージング)ファイルをコミットする  
  `git commit`

* インデックス(ステージング)ファイルをワーキングファイルに戻す  
  `git reset HEAD`

* ローカルコミットをリモートリポジトリにプッシュする  
  `git push $remote_name $branch_name`

* 別ブランチをマージする  
  ブランチ元> `git merge $target_branch`

* ローカルの変更を元に戻したい
  * 単一のファイルのみ  
    `git checkout -- $file_path`

  * 最新のリビジョンまで戻したい  
    `git checkout .`

* ローカルでリモートブランチに対してブランチを切りたい  
  `git checkout -b $local_branch $remote_branch`

* ワーキングファイルの変更点を確認する  
  `git diff`

* インデックス(ステージング)ファイルの変更点を確認する  
  `git diff --cached`

* 今回コミットした変更点をみる  
  `git diff HEAD^..HEAD`

* 2つのブランチを比較する  
  `git diff $branch1 $branch2`

* ファイルの比較  
  `git diff -- $file_path`

* ブランチの一覧表示(リモートブランチも含める)  
  `git branch -a`

* ローカルブランチの削除  
  `git branch --delete $branch_name`

* マージしていないローカルブランチの削除  
  `git branch -D $branch_name`

* リモートブランチの削除  
  `git push --delete $remote_name $branch_name`

* gitリポジトリのリモートのURLを確認する  
  `git remote -v`

* ローカルブランチのトラッキングブランチを表示する  
  `git branch -vv`

* ワーキングファイルを一時退避する  
  `git stash save "$save_message"`

* stashから作業領域に戻す  
`git stash apply $ID`

* stashの一覧を表示する  
`git stash list`

* stashから削除する  
  `git stash drop $ID`