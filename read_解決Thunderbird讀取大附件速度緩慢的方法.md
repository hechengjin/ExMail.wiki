當讀到一封帶有大檔附件的信件時速度異常緩慢，CPU衝到100%，要等一陣子後該信件才會顯示出來，系統才恢復正常。今天終於受不了而開始尋找問題癥結，後來在[HOWTO: Speedup downloading large attachments in Thunderbird](https://www.hmailserver.com/forum/viewtopic.php?t=2331)看到一個解決方法；Oh my god! 是2005年的Post，會不會太舊無效啊？還是姑且一試好

由Thunderbird的【功能表】→【工具】→【選項】→【進階】，〔一般頁籤〕→〔進階組態設定〕，按〔組態編輯器〕。
在篩選器裡輸入fetch，把mail.imap.fetch_by_chunks與mail.server.default.fetch_by_chunks由true改成false
據文內的說明，Thunderbird預設以小區塊的大小來讀附件，因此把預設值設成false以取消此種讀檔方法。設好了，觀察個幾天看看。