# 巻き戻し作業まとめ

## 決定した方法
1. 現行のdevelopのバックアップを行う
2. stagingブランチを元に巻き戻しdevelopブランチを作成する

### 実行したコマンド
ブランチのバックアップの作成  
git branch -m develop verification/develop_backup  
ローカル環境のstagingを元に巻き戻しdevelopブランチを作成  
git branch develop staging  
バックアップブランチのプッシュ  
git push origin verification/develop_backup  
巻き戻しdevelopブランチのプッシュ  
git push -f origin develop  

### 問題点
* 変更者側では巻き戻しdevelopを最新として認識してもらえるが別のローカル環境でそれぞれdevelopブランチのチェックサムを行うようでmergeを行おうとしてしまう点
* 変更者の環境でバックアップブランチが変更前のdevelop、stagingのmergeした状態のものが作られてしまう

## 失敗した方法  
リセットを行いヘッダーのプッシュを行う  
git reset --hard [commitID]  
git push -f origin HEAD^:verification/rollback

リベースでコミットの排除を行う  
git rebase -i [commitID]  
git push -f origin HEAD^:verification/rollback

コミットを結合してrevert  
git rebase -i [commitID]  
git revert [commitID]  