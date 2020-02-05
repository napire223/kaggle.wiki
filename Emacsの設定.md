Welcome to the kaggle wiki!
* 画面のスクロール設定  
(setq scroll-conservatively 1)  
* バックアップファイルを作成しない設定  
(setq make-backup-files t)  ;; スタートアップメッセージを表示させない                                                                                                                                                                     
;;(setq inhibit-startup-message t)                                                                                                                                                                          
;;バックアップファイルを作成しない                                                                                                                                                                          
(setq make-backup-files nil)                                                                                                                                                                                
;;ページスクロールを一行ごとにする                                                                                                                                                                          
(setq scroll-conservatively 1)                                                                                                                                                                              
(electric-indent-mode 1)                                                                                                                                                                                    
;; 列数を表示する                                                                                                                                                                                           
;;(column-number-mode t)                                                                                                                                                                                    
;; 行数を表示する                                                                                                                                                                                           
;;(global-linum-mode t)                                                                                                                                                                                     
;; C-kで行全体を削除する                                                                                                                                                                                    
(setq kill-whole-line t)                                                                                                                                                                                    
                                                                                                                                                                                                            
(add-hook 'python-mode-hook                                                                                                                                                                                 
          '(lambda()                                                                                                                                                                                        
             (setq indent-tabs-mode nil)                                                                                                                                                                    
             (setq indent-level 4)                                                                                                                                                                          
             (setq python-indent 4)))  