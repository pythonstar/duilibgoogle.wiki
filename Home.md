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

class CMyApp: public CWinApp
{
public:
	CMyApp();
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
- 主界面头文件：
```
class CMainWnd : public CBaseMainWnd
{
public:
	enum { WM_USERMSG = WM_USER + 1 };
public:
	CMainWnd();
	~CMainWnd();
	void OnPrepare(TNotifyUI& msg);

protected:
	DUI_DECLARE_MESSAGE_MAP()
	LRESULT OnCreate(UINT uMsg, WPARAM wParam, LPARAM lParam, BOOL& bHandled);
	virtual void Notify(TNotifyUI& msg);
	virtual CControlUI* CreateControl(LPCTSTR pstrClass);

	virtual LRESULT HandleMessage(UINT uMsg, WPARAM wParam, LPARAM lParam);
	//virtual LRESULT HandleCustomMessage(UINT uMsg, WPARAM wParam, LPARAM lParam, BOOL& bHandled);

	virtual void ShowTrayMenu();
	virtual void UpdateOthers(BOOL bShow);
	virtual int ShowMessageBox(int nMsgType, LPCTSTR lpszText);
	virtual void ShowRegDialog();
	virtual void CheckUpdateBegin();
	virtual void SetTitle(LPCTSTR lpszTitle);
	LRESULT OnUpdateProgress(UINT uMsg, WPARAM wParam, LPARAM lParam, BOOL& bHandled);

	virtual LPCTSTR GetResourceID() const {
		return MAKEINTRESOURCE(IDR_ZIPRES);
	}


public:
	void Init();

	void OnBtnClickStart();
	
	LRESULT OnDropFiles(UINT uMsg, WPARAM wParam, LPARAM lParam, BOOL& bHandled);

	void ShowItemContextMenu(int nPosX, int nPosY);
public:

	//list
	CListUI *m_lstFile;
	CButtonUI *m_btnAddFile;
	CButtonUI *m_btnDel;
	CButtonUI *m_btnClear;
	CButtonUI *m_btnAbout;
	CButtonUI *m_btnStart;

	//设置页面控件
	//////////////////////////////////////////////////////////////////////////
	CEditUI *m_edtImageSavePath;
	CButtonUI *m_btnSelSavePath;
	COptionUI *m_chkAutoNumber;
	COptionUI *m_chkShowPreview;
	COptionUI *m_chkAutoShutdown;
	CComboUI *m_cmbSelector;

public:
	CTabLayoutUI*	m_uiTabCtrl;

	//添加了多少个文件
	int	m_nAddedFileCount;
	//要转换的文件格式
	CString m_strConvertToExt;
};
```
