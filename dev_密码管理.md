1.密码管理过期的账号(即已删除的账号)也能读取出来

`
let passwordmanager = Cc["@mozilla.org/login-manager;1"].getService(Ci.nsILoginManager);
    let logins = passwordmanager.getAllLogins();
    let fullEmail;
    let username;
    let hostname;
    let fullinfo = "[";
    for (let i = 0; i < logins.length; i++)
    {
        username = logins[i].username;
        hostname = logins[i].hostname;
         let fullEmail = username + "@";
        let token = hostname.split(".");
        for (let ii = 1; ii < token.length; ii++){
            fullEmail = fullEmail + token[ii] + ".";
        }

        let accoutlogin = fullEmail.substr(0, fullEmail.length - 1);

        fullinfo += ( "{" + '"username"'+":" +'"' + accoutlogin +'"' + ","+ '"passowrd"' +":" + '"' +logins[i].password +'"' + "},");

    }
    
    fullinfo += "]";
  //[{"username":"A1@139.com","passowrd":"aabbb"},{"username":"A2@126.com","passowrd":"ffds"},]`