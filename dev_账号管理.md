1.获取所有账号的完整邮箱

let fullinfo = "[";

    let accountmanager = Cc["@mozilla.org/messenger/account-manager;1"].getService(Ci.nsIMsgAccountManager);

    for (let i = 0; i < accountmanager.accounts.Count(); i++){
        var account = accountmanager.accounts.GetElementAt(i).QueryInterface(Components.interfaces.nsIMsgAccount);
        var server = account.incomingServer;
        fullinfo += ( "'" + server.rootFolder.prettyName +"'" + ",");        
//获取identity 

       var identities = account.identities;
        for (var j = 0; j < identities.Count(); ++j) {
            var identity = identities.GetElementAt(j).QueryInterface(Components.interfaces.nsIMsgIdentity);
            if (identity.email == emailAddress)
                return identity;
        }  
 
 }
      
     fullinfo += "],";`

如果现在添加有两个邮件A1@139.com和A2@126.com，fullinfo输出：['A1@139.com','A2@126.com',],