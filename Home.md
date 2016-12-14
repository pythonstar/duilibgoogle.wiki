## 使用方法
- 创建一个win应用程序（非控制台非MFC窗口的）。

- 首先在stdafx.h中引用DuiLib：
```
#include "..\..\..\..\pythonstar\duilibgoogle\DuiLib\UIlib.h"
using namespace DuiLib;
```

- 入口函数_tWinMain代码：
```

int APIENTRY _tWinMain(HINSTANCE hInstance,
                     HINSTANCE hPrevInstance,
                     LPTSTR    lpCmdLine,
                     int       nCmdShow)
{
	UNREFERENCED_PARAMETER(hPrevInstance);
	UNREFERENCED_PARAMETER(lpCmdLine);

	CPaintManagerUI::SetInstance(hInstance);                                               //加载XML的时候，需要使用该句柄去定位EXE的路径，才能加载XML的路径
#ifdef _DEBUG
	CPaintManagerUI::SetResourcePath(CPaintManagerUI::GetInstancePath() + _T("skin"));
#else
	//CPaintManagerUI::SetResourceZip(CPaintManagerUI::GetInstancePath() + _T(".\\skin\\skin.zip"));
#endif


	HRESULT Hr = ::CoInitialize(NULL);
	if (FAILED(Hr)) return 0;

	//决定是哪个APP
	InitAppdata();
	CMyApp theApp;
	theApp.InitApplication();
	AfxWinInit(::GetModuleHandle(NULL), NULL, ::GetCommandLine(), 0);  
	g_theApp = &theApp;

	APPCONFIG config;
	g_config = &config;
	g_config->LoadConfig();

	CMainWnd* pFrame = new CMainWnd();
	if (pFrame == NULL) return 0;
	pFrame->Create(NULL, APPNAME_CH, UI_WNDSTYLE_FRAME, WS_EX_ACCEPTFILES, 0, 0, 800, 572);
	pFrame->CenterWindow();
	pFrame->ShowModal();

	::CoUninitialize();

	return 0;
}
```

其中CMyApp是为了方便使用MFC的注册表操作数据定义的，如果没有需要可以不使用该方法：
```
#pragma once

class CAlbumDownApp : public CWinApp
{
public:
	CAlbumDownApp();
};


CMyApp::CMyApp() : CWinApp(g_sAPPNAME_CH)
{
	if ( g_sAPPNAME.IsEmpty() ){
		assert(0);
	}
	//SetRegistryKey(g_sAPPNAME);
	SetRegistryKey(_T("应用程序向导生成的本地应用程序"));
	// TODO: 在此处添加构造代码，
	// 将所有重要的初始化放置在 InitInstance 中
}
```

