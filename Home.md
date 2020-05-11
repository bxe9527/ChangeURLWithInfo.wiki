###   发送信息的网页1
    [DllImport("__Internal")]
    private static extern void SetUserInfo(string key, string value);
  void Start()
  {
      SetUserInfo("自定义关键字Key","要发送的信息内容：你好");
  }

###   接送信息的网页2
    [DllImport("__Internal")]
    private static extern void GetUserInfo(string key);
    void Start()
    {
      GetUserInfo("自定义关键字Key");
    }
    void Getvalue(string value)//这个方法在发布出来的js里被调用了
    {
       Debug.Log("自定义关键字Key的内容是："+value);
    }


###   需要一个jslib的dll文件，内容：
      var GetLabInfo={	
	RemoveKey:function(key){
	  var key3 = Pointer_stringify(key);
	  localStorage.removeItem(key3);
	  console.log("移除缓存key===="+key3);
	},
	
	SetUserInfo : function(key,value) {

	       console.log("  key  "+key);
	       var key1 = Pointer_stringify(key);
		   var value1 = Pointer_stringify(value);
		   localStorage.removeItem(key1);
	       localStorage.setItem(key1,value1);
		   var msg=localStorage.getItem(key1);
	       console.log("  msg  "+msg);
	},

	GetUserInfo : function(key) {
	
	     console.log("开始监听事件key===="+key);

	     console.log(window.gameInstance+"  ");
         var key2 = Pointer_stringify(key);
		 
	     console.log("  msg  "+msg);
         if (localStorage.getItem(key2) != null) 
		 {
	      var msg=localStorage.getItem(key2);
		  window.gameInstance.SendMessage('GetParentLinkInfo', 'GetValue',msg);
	     }
		 else
		 {
		  console.log("  获取值为空，没有键  ");
		  var msg1="null";
		  window.gameInstance.SendMessage('GetParentLinkInfo', 'GetValue',msg1);
		 }
	   },	
        };
        mergeInto(LibraryManager.library,GetLabInfo);

