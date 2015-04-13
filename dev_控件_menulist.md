1.xul中直接把数据填充

`<menulist wsm_persist="true" id="server.socketType"
                      oncommand="secureSelect();">
              <menupopup id="server.socketTypePopup">
                <menuitem value="0" label="&connectionSecurityType-0.label;"/>
                <menuitem id="connectionSecurityType-1"
                          value="1" label="&connectionSecurityType-1.label;"
                          disabled="true"/>
                <menuitem value="2" label="&connectionSecurityType-2.label;"
                          hidefor="nntp"/>
                <menuitem value="3" label="&connectionSecurityType-3.label;"/>
              </menupopup>
            </menulist>`

2.动态加入数据，并默认选中第一个

<menulist wsm_persist="true" id="domain.name" hidden="true"
                      oncommand="gEmailConfigWizard.domainSelect();">
                        </menulist>

var domainctrl = document.getElementById("domain.name");
domainctrl.appendItem("@126.com","@126.com","description");
domainctrl.appendItem("@163.com","@163.com","description2");
domainctrl.selectedIndex = 0;

获取选中的值 ：
var seldomain = document.getElementById("domain.name").value;


