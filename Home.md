# 巻き戻し作業まとめ

## 決定した方法
1. 現行developのバックアップを行う
2. stagingブランチを元に巻き戻しdevelopブランチを作成する

### 解決法  
いったん退避ブランチを作り、巻き戻し前と後のdevelopブランチに関係がないことをプッシュしてからそれぞれのブランチをリネームして差し替える
* stagingからstaging一時保存ブランチを用意する  
git branch verification/staging_backup staging
* staging一時保存ブランチをプッシュ  
git push origin verification/staging_backup staging  
* developから巻き戻しdevelopブランチにリネーム  
git branch -m develop verification/develop_backup  
* 巻き戻しブランチをプッシュ  
git push origin verification/develop_backup  
* staging一時保存ブランチをdevelopにリネーム
git branch -m verification/staging_backup develop
* developを強制プッシュ
git push -f origin develop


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