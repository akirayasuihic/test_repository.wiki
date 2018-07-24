巻き戻し作業まとめ

失敗した方法  
リセットを行いヘッダーのプッシュを行う  
git reset --hard [commitID]  
git push -f origin HEAD^:verification/rollback

リベースでコミットの排除を行う  
git rebase -i [commitID]  
git push -f origin HEAD^:verification/rollback

コミットを結合してrevert  
git rebase -i [commitID]  
git revert [commitID]  