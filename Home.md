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
- 主界面源码：
```
#include "MainWnd.h"
#include "Resource.h"
#include "ControlEx.h"


DUI_BEGIN_MESSAGE_MAP(CMainWnd, CBaseMainWnd)
DUI_END_MESSAGE_MAP()


CMainWnd::CMainWnd(){
	g_pMainWnd = this;
	g_pPaintManager = &m_PaintManager;

	//初始化语言
	HINSTANCE hInstance = GetModuleHandle(NULL);
	if ( hInstance==NULL ){
		return ;
	}
	DWORD dwLanguageId = GetLanguageID();
	switch(dwLanguageId)
	{
	case LANGUAGE_SIMPLIFIED:
		//LoadString(hInstance,IDS_STRING_NOTICE_EN,str_notice,MAX_PATH);
		break;
	case LANGUAGE_TRADITIONAL:
		//LoadString(hInstance,IDS_STRING_NOTICE_S,str_notice,MAX_PATH);
		break;
	case LANGUAGE_ENGLISH:
		//LoadString(hInstance,IDS_STRING_NOTICE_T,str_notice,MAX_PATH);
		break;
	}

}

CMainWnd::~CMainWnd(){
}

LRESULT CMainWnd::OnCreate(UINT uMsg, WPARAM wParam, LPARAM lParam, BOOL& bHandled)
{
	__super::OnCreate(uMsg, wParam, lParam, bHandled);
	m_hIcon = ::LoadIcon(GetModuleHandle(NULL), MAKEINTRESOURCE(IDI_MAIN));	//mod:main
	this->SetIcon(IDI_MAIN);

	Init();

	SetTitle(g_sAPPNAME_CH);

	OnCreateEnd();

	return 0;
}

CControlUI* CMainWnd::CreateControl(LPCTSTR pstrClass)
{
	if (_tcscmp(pstrClass, _T("pageConvert")) == 0) {
		return new CPageConvertUI;
	}
	else if (_tcscmp(pstrClass, _T("pageSetting")) == 0) {
		return new CPageSettingUI;
	}
	else if (_tcscmp(pstrClass, _T("pageAbout")) == 0) {
		return new CPageAboutUI;
	}
	return NULL;
}

//获取控件指针
void CMainWnd::Init()
{
	CString strUrl;

	m_lblTitle = static_cast<CLabelUI*>(m_PaintManager.FindControl(_T("lblTitle")));
	m_uiTabCtrl = static_cast<CTabLayoutUI*>(m_PaintManager.FindControl(_T("tabSwitch")));
	m_lstFile = static_cast<CListUI*>(m_PaintManager.FindControl(_T("lstFile")));
	m_txtStatus = static_cast<CTextUI*>(m_PaintManager.FindControl(_T("txtStatus")));

	m_btnAddFile = static_cast<CButtonUI*>(m_PaintManager.FindControl(_T("btnAddFile")));
	m_btnDel = static_cast<CButtonUI*>(m_PaintManager.FindControl(_T("btnDel")));
	m_btnClear = static_cast<CButtonUI*>(m_PaintManager.FindControl(_T("btnClear")));
	m_btnAbout = static_cast<CButtonUI*>(m_PaintManager.FindControl(_T("btnAbout")));
	m_btnStart = static_cast<CButtonUI*>(m_PaintManager.FindControl(_T("btnStart")));

	//设置页面控件
	//////////////////////////////////////////////////////////////////////////
	m_edtImageSavePath = static_cast<CEditUI*>(m_PaintManager.FindControl(_T("edtImageSavePath")));
	m_btnSelSavePath = static_cast<CButtonUI*>(m_PaintManager.FindControl(_T("btnSelSavePath")));
}


//初始化控件的数据
void CMainWnd::OnPrepare(TNotifyUI& msg){
	CString str;

	//设置页面控件
	//////////////////////////////////////////////////////////////////////////
	m_edtImageSavePath->SetText(g_config->strSavePath);
	m_chkAutoNumber->Selected(g_config->bNeedNo==TRUE);
	m_chkShowPreview->Selected(g_config->nViewMode!=0);
	m_chkAutoShutdown->Selected(g_config->bAutoShutPC==TRUE);
}

LRESULT CMainWnd::HandleMessage(UINT uMsg, WPARAM wParam, LPARAM lParam)
{
	LRESULT lRes = 0;
	BOOL bHandled = TRUE;
	switch (uMsg) {
	case USERMSG_PROGRESS:	lRes = OnUpdateProgress(uMsg, wParam, lParam, bHandled); break;
	case WM_CREATE:			lRes = OnCreate(uMsg, wParam, lParam, bHandled); break;
	case WM_FINDFILESSTART:	lRes = OnFindFilesBegin(uMsg, wParam, lParam, bHandled); break;
	case WM_FINDFILESEND:	lRes = OnFindFilesEnd(uMsg, wParam, lParam, bHandled); break;
	case WM_DROPFILES:		lRes = OnDropFiles(uMsg, wParam, lParam, bHandled); break;
	default:
		//if ( uMsg!=0x20 && uMsg!=0x200 ) {
		//	TRACE(_T("msg: %08X\n"), uMsg);
		//}
		bHandled = FALSE;
	}
	if (bHandled) return lRes;
	//if (m_PaintManager.MessageHandler(uMsg, wParam, lParam, lRes)) return lRes;
	return __super::HandleMessage(uMsg, wParam, lParam);
}

//屏蔽双击全屏,最大化
//LRESULT CMainWnd::HandleCustomMessage(UINT uMsg, WPARAM wParam, LPARAM lParam, BOOL& bHandled){
//	if(WM_NCLBUTTONDBLCLK == uMsg) {
//		bHandled = true;
//		return 0;
//	}
//	return __super::HandleCustomMessage(uMsg, wParam, lParam, bHandled);
//}

void CMainWnd::ShowTrayMenu()
{
	CMenuWnd* pMenu = new CMenuWnd(_T("menu.xml"));
	if( pMenu == NULL ) { return; }
	POINT pt;
	GetCursorPos(&pt);
	//::ClientToScreen(*this, &pt);
	pMenu->Init(m_lblTitle, pt);
}

void CMainWnd::Notify(TNotifyUI& msg){
	BOOL bShift = (GetKeyState(VK_SHIFT) & 0x8000);
	BOOL bCtrl = (GetKeyState(VK_CONTROL) & 0x8000);
	CDuiString name = msg.pSender->GetName();

	if( msg.sType == DUI_MSGTYPE_WINDOWINIT) {
		OnPrepare(msg);
	}else if (msg.sType == DUI_MSGTYPE_CLICK) {
		if (name == _T("closebtn")) {
			PostQuitMessage(0);
		}else if (name == _T("minbtn")) {
			SendMessage(WM_SYSCOMMAND, SC_MINIMIZE, 0);
		}else if (name == _T("maxbtn")) {
			SendMessage(WM_SYSCOMMAND, SC_MAXIMIZE, 0);
		}else if (name == _T("restorebtn")) {
			SendMessage(WM_SYSCOMMAND, SC_RESTORE, 0);
		}else if (name == _T("menubtn")) {
			CMenuWnd* pMenu = new CMenuWnd(_T("menu.xml"));
			if( pMenu == NULL ) { return; }
			POINT pt = {msg.ptMouse.x, msg.ptMouse.y + 5};
			::ClientToScreen(*this, &pt);
			pMenu->Init(msg.pSender, pt);
		}else if (name == _T("btnAddFile")) {
			vector<CString> *pvtFilePath = new vector<CString>;
			Star::File::BrowseFiles(*pvtFilePath, _T("All Files(*.*)|*.*||"));
			AddFiles(pvtFilePath);
		}else if (name == _T("btnDel")) {
			int nItem = m_lstFile->GetCurSel();
			if ( nItem!=-1 ) {
				CControlUI* pCtrl = m_lstFile->GetItemAt(nItem);
				PFILEINFO pItem = PFILEINFO(PBYTE(NULL) + pCtrl->GetTag());
				if ( pItem ) {
					BOOL bFound = FALSE;
					for ( vector<PFILEINFO>::iterator i = m_vtFiles.begin(); i != m_vtFiles.end();  ) {
						PFILEINFO pFile = *i;
						if ( pFile==pItem ) {
							i = m_vtFiles.erase(i);
							bFound = TRUE;
							break;
						}else{
							++i;
						}
					}//end for
				}
				m_lstFile->RemoveAt(nItem);
			}
		}else if (name == _T("btnClear")) {
			m_lstFile->RemoveAll();
			m_vtFiles.clear();
		}else if (name == _T("btnAbout")) {
			OnViewHelp();
		}else if (name == _T("selall")) {
			//全选
			CCheckBoxUI *pCheckBox = (CCheckBoxUI *)msg.pSender;
			bool bChecked = !pCheckBox->GetCheck();
			for ( vector<PFILEINFO>::iterator it = m_vtFiles.begin(); it != m_vtFiles.end(); ++it ) {
				PFILEINFO pAlbum = *it;
				//pAlbum->pCheckBox->SetCheck(bChecked);
			}//end for
		}else if (name == _T("btnOpenSavePath")) {
			//打开图片保存目录
			ShellExecute(NULL, _T("open"), _T("explorer.exe"), g_config->strSavePath, NULL, SW_NORMAL);
		}else if (msg.pSender == m_btnSelSavePath) {
			//设置图片保存目录
			CString strPath = Star::File::BrowseFolder(GetHWND(), g_config->strSavePath);
			if ( strPath.IsEmpty()==FALSE && GetFileAttributes(strPath)!=-1 ) {
				Star::Common::PathWithSlash(strPath);
				m_edtImageSavePath->SetText(strPath);
				g_config->strSavePath = strPath;
				g_config->SaveConfig();
			}
		}else if (name == _T("btnCheckUpdate")) {
			OnCheckUpdate();
		}
	}else if (msg.sType == _T("menu") || msg.sType == _T("headerclick")) {
		//POINT pt = {msg.ptMouse.x, msg.ptMouse.y + 5};
		//::ClientToScreen(*this, &pt);
		//ShowItemContextMenu(pt.x, pt.y);
	}else if (msg.sType == _T("selectchanged")) {

	}else if (msg.sType == DUI_MSGTYPE_ITEMCLICK) {

	}else if (msg.sType == _T("itemselect")){
		int iOldSel = msg.lParam;
		//if( msg.pSender == m_cmbInput ) {
		//}
	}else if (msg.sType == _T("textchanged")) {
	}else if (msg.sType == _T("menuinit")) {
		//用于给菜单进行初始化操作的
		//int nMenuId = msg.wParam;
		//if ( nMenuId==2 ) {
		//	CPaintManagerUI *pPaintManager = (CPaintManagerUI *)msg.lParam;
		//	if ( pPaintManager ) {
		//		CCheckBoxUI *pCheckShowFilter = static_cast<CCheckBoxUI*>(pPaintManager->FindControl(_T("checkShowFilter")));
		//		if ( pCheckShowFilter ) {
		//		}
		//	}
		//}

	}else if (msg.sType == _T("menuitem")) {
		if ( name==_T("menuSetting") ) {
			//ShowCenter();
			//m_uiTabCtrl->SelectItem(2);
		}else if ( name==_T("menuCheckUpdate") ) {
			OnCheckUpdate();
		}else if ( name==_T("menuViewHome") ) {
			OnVisitHomePage();
		}else if ( name==_T("menuEmailme") ) {
			OnEmailMe();
		}else if ( name==_T("menuExit") ) {
			Shell_NotifyIconA(NIM_DELETE,(PNOTIFYICONDATAA)&m_popMsg);
			PostQuitMessage(0);
		}
	}else if ( msg.sType == DUI_MSGTYPE_RETURN ) {
	}

}

LRESULT CMainWnd::OnDropFiles(UINT uMsg, WPARAM wParam, LPARAM lParam, BOOL& bHandled)
{
	char szFilePath[MAX_PATH * 2 + 4] = {};
	HDROP hDrop = (HDROP)wParam;

	int nCount = ::DragQueryFile(hDrop, -1, NULL, 0);
	if ( nCount > 0 ) {
		vector<CString> *pvtFilePath = new vector<CString>;

		for ( int i = 0; i < nCount; ++i ) {
			::DragQueryFile(hDrop, i, szFilePath, _countof(szFilePath));
			pvtFilePath->push_back(szFilePath);
		}//end for

		AddFiles(pvtFilePath);
	}

	::DragFinish (hDrop);
	__super::OnDrogFile(uMsg, wParam, lParam, bHandled);
	return 0;
}

//加载文件
void CMainWnd::AddFiles(vector<CString> *pvtFilePath)
{
	//todo。。禁用添加文件按钮
	
	AfxBeginThread(ThreadFindFilesAndShow, (LPVOID)pvtFilePath);
}


//查找目录下的文件并显示出来
UINT CMainWnd::ThreadFindFilesAndShow(LPVOID lParam)
{
	DWORD dwAttr = 0;
	FILEINFO *pFile = NULL;
	vector<CString> *pvtFilePaths = (vector<CString> *)lParam;
	CMainWnd *pDlg = g_pMainWnd;
	pDlg->SendMessage(WM_FINDFILESSTART);


	//不再清除，支持连续添加
	//pDlg->ClearPhotoList();
	//pDlg->m_lstFile->RemoveAll();
	//////////////////////////////////////////////////////////////////////////

	for ( vector<CString>::iterator i = pvtFilePaths->begin(); i != pvtFilePaths->end(); ++i ) {
		dwAttr = GetFileAttributes(*i);
		if ( dwAttr!=-1 ) {
			if ( dwAttr & FILE_ATTRIBUTE_DIRECTORY ) {
				pDlg->FindFiles(*i);
			}else{
				pFile = new FILEINFO;
				if ( pFile!=NULL ){
					pFile->strFilePath = *i;
					pFile->strName = Star::Common::GetFileName(pFile->strFilePath);
					pFile->nFileSize = (int)Star::Common::GetFileSize(pFile->strFilePath);
					pDlg->FindOneFile(pFile, pFile->strFilePath);
				}
			}
		}

	}//end for

	delete pvtFilePaths;

	//pDlg->ShowFiles();

	pDlg->SendMessage(WM_FINDFILESEND);

	return 0;
}

void CMainWnd::FindOneFile(FILEINFO *pPhoto, const CString&strFilePath)
{
	//先过滤重复，例如多次拖放相同的文件
	BOOL bFound = FALSE;
	for ( vector<PFILEINFO>::iterator i = m_vtFiles.begin(); i != m_vtFiles.end(); ++i ) {
		PFILEINFO pFile = *i;
		if ( pFile->strFilePath==pPhoto->strFilePath ) {
			bFound = TRUE;
			break;
		}
	}//end for

	++m_nAddedFileCount;
	if ( bFound==FALSE ) {
		m_vtFiles.push_back(pPhoto);
		SendMessage(WM_ADDONEITEM, 0, (LPARAM)pPhoto);
	}
}

//查找目录下的文件
void CMainWnd::FindFiles(const CString&strPhotoPath)
{
	//检查目录是否存在
	if ( GetFileAttributes(strPhotoPath)==-1 ){
		return;
	}

	//尾部确保为斜杠
	CString	strDir = strPhotoPath;
	Star::Common::PathWithSlash(strDir);

	//ClearPhotoList();
	FILEINFO *pPhoto = NULL;

	int			nFindCount = 0;
	int			nPos = 0;
	CString		strFileName;
	CFileFind	finder;
	BOOL		bWorking = finder.FindFile(strDir+_T("*.*")); 
	while ( bWorking ){
		bWorking = finder.FindNextFile(); 
		//skip . and ..,skip if IsDirectory
		if (finder.IsDots()){
			continue;
		}else if (finder.IsDirectory()){
			FindFiles(finder.GetFilePath());
		}else { 
			strFileName = finder.GetFileName();
			nPos = strFileName.ReverseFind('.');
			if ( nPos==-1 ){
				continue;
			}

			strFileName = strFileName.Mid(nPos+1);
			strFileName.MakeLower();
			pPhoto = new FILEINFO;
			if ( pPhoto!=NULL ){
				pPhoto->nFileSize = (int)finder.GetLength();
				pPhoto->strName = finder.GetFileName();
				pPhoto->strFilePath = finder.GetFilePath();
				FindOneFile(pPhoto, pPhoto->strFilePath);
				AppendTextV("已找到 %d 个文件", ++nFindCount);
			}

		} 
	}
	finder.Close();
}

void CMainWnd::ShowFiles()
{
	
}

LRESULT CMainWnd::OnFindFilesBegin(UINT uMsg, WPARAM wParam, LPARAM lParam, BOOL& bHandled)
{
	m_btnAddFile->SetEnabled(false);
	m_btnDel->SetEnabled(false);
	m_btnClear->SetEnabled(false);
	m_nAddedFileCount = 0;
	AppendText("正在加载文件，请稍等……");

	return 0;
}
LRESULT CMainWnd::OnFindFilesEnd(UINT uMsg, WPARAM wParam, LPARAM lParam, BOOL& bHandled)
{
	m_btnAddFile->SetEnabled(true);
	m_btnDel->SetEnabled(true);
	m_btnClear->SetEnabled(true);

	if ( m_nAddedFileCount==0 ){
		AppendTextV("未导入任何文件，请重新选择文件");
	}else{
		AppendTextV("共导入 %d 个文件", m_nAddedFileCount);
	}

	return 0;
}
```

- TAB页面ControlEx.h：
```
#pragma once

CPaintManagerUI *g_pPaintManager;

class CPageConvertUI : public CContainerUI
{
public:
	CPageConvertUI()
	{
		CDialogBuilder builder;
		CContainerUI* pPage = static_cast<CContainerUI*>(builder.Create(_T("pageConvert.xml"), (UINT)0, 0, g_pPaintManager));
		if (pPage) {
			this->Add(pPage);
		}
		else {
			this->RemoveAll();
			return;
		}
	}
};

class CPageSettingUI : public CContainerUI
{
public:
	CPageSettingUI()
	{
		CDialogBuilder builder;
		CContainerUI* pPage = static_cast<CContainerUI*>(builder.Create(_T("pageSetting.xml"), (UINT)0, 0, g_pPaintManager));
		if (pPage) {
			this->Add(pPage);
		}
		else {
			this->RemoveAll();
			return;
		}
	}
};

class CPageAboutUI : public CContainerUI
{
public:
	CPageAboutUI()
	{
		CDialogBuilder builder;
		CContainerUI* pPage = static_cast<CContainerUI*>(builder.Create(_T("pageAbout.xml"), (UINT)0, 0, g_pPaintManager));
		if (pPage) {
			this->Add(pPage);
		}
		else {
			this->RemoveAll();
			return;
		}
	}
};

//class CDialogBuilderCallbackEx : public IDialogBuilderCallback
//{
//public:
//	CControlUI* CreateControl(LPCTSTR pstrClass) 
//	{
//		if (_tcscmp(pstrClass, _T("pageWeb")) == 0) {
//			return new CPageWebUI;
//		}
//		else if (_tcscmp(pstrClass, _T("pageDown")) == 0) {
//			return new CPageDownUI;
//		}
//		else if (_tcscmp(pstrClass, _T("pageSetting")) == 0) {
//			return new CPageSettingUI;
//		}
//		else if (_tcscmp(pstrClass, _T("pageAbout")) == 0) {
//			return new CPageAboutUI;
//		}
//		return NULL;
//	}
//};
```