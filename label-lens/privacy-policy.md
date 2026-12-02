# Label Lens for Salesforce — Privacy Policy

_Last updated: 2026-12-02_

Label Lens for Salesforce ("the extension") is a Chrome extension that helps you build Salesforce data export queries and import templates by field label.

## Data we collect

**None.** The extension has no server. The developer does not collect, receive, store, sell or share any data about you or your Salesforce org.

## What the extension does on your computer

- **Salesforce session** — It reads the `sid` cookie of the Salesforce tab you opened it from, to call **your own org's** Salesforce REST API on your behalf. The session is kept only in the page's memory while the extension tab is open. It is never written to storage and never sent anywhere other than your Salesforce org.
- **What it reads from Salesforce** — Object and field definitions (describe), whether the org is a sandbox, and your user's display name and language setting (to show the extension in your language). It never creates, changes or deletes records.
- **Generated files** — SOQL queries and Excel templates are built inside your browser. Excel files are saved only where you download them.
- **Salesforce Inspector Reloaded** — To open your SOQL in Inspector, the extension checks inside your browser whether Inspector is installed (by loading its `chrome-extension://` page). No data leaves your browser for this.
- **Ko-fi link** — The support link opens ko-fi.com only when you click it. The extension loads no Ko-fi script and sends nothing to Ko-fi.

## Permissions

| Permission | Why |
| --- | --- |
| `cookies` | Read the Salesforce session cookie to call your org's API |
| `activeTab` | Know which Salesforce org the tab you clicked from belongs to |
| `scripting` | Open Salesforce Inspector Reloaded with your SOQL filled in |
| Host access to `*.salesforce.com`, `*.force.com`, `*.salesforce-setup.com` | Call your org's Salesforce REST API; recognize the Salesforce tab (including Setup pages) you opened the extension from |

## Changes

If the extension's data handling changes, this page will be updated before the new version is published.

## Contact

Please open an issue at https://github.com/sonmit001/openView/issues.

---

# Label Lens for Salesforce — 개인정보처리방침

_최종 수정: 2026-12-02_

Label Lens for Salesforce(이하 "확장")는 필드 라벨로 Salesforce 데이터 추출 쿼리와 적재 양식을 만드는 Chrome 확장입니다.

## 수집하는 개인정보

**없습니다.** 확장에는 서버가 없으며, 개발자는 사용자나 Salesforce org 에 관한 어떤 데이터도 수집·수신·저장·판매·공유하지 않습니다.

## 확장이 사용자 컴퓨터에서 하는 일

- **Salesforce 세션** — 확장을 연 Salesforce 탭의 `sid` 쿠키를 읽어 **본인 org** 의 Salesforce REST API 를 호출합니다. 세션은 확장 탭이 열려 있는 동안 메모리에만 두며, 저장하거나 본인 org 외의 곳으로 보내지 않습니다.
- **Salesforce 에서 읽는 정보** — 개체·필드 정의(describe), sandbox 여부, 사용자 표시 이름과 언어 설정(확장 화면을 사용자 언어로 보여 주기 위해). 레코드를 만들거나 수정·삭제하지 않습니다.
- **생성 파일** — SOQL 과 엑셀 양식은 브라우저 안에서 만들어지며, 엑셀 파일은 사용자가 내려받은 위치에만 저장됩니다.
- **Salesforce Inspector Reloaded** — SOQL 을 Inspector 로 열기 위해 Inspector 설치 여부를 브라우저 안에서 확인합니다(`chrome-extension://` 페이지 확인). 이 과정에서 데이터가 브라우저 밖으로 나가지 않습니다.
- **Ko-fi 링크** — 후원 링크는 누를 때만 ko-fi.com 을 엽니다. 확장은 Ko-fi 스크립트를 불러오지 않으며 Ko-fi 로 아무것도 보내지 않습니다.

## 권한

| 권한 | 사유 |
| --- | --- |
| `cookies` | 본인 org API 호출을 위한 Salesforce 세션 쿠키 읽기 |
| `activeTab` | 아이콘을 누른 탭이 어느 Salesforce org 인지 확인 |
| `scripting` | SOQL 이 채워진 Salesforce Inspector Reloaded 열기 |
| `*.salesforce.com`, `*.force.com`, `*.salesforce-setup.com` 접근 | 본인 org 의 Salesforce REST API 호출, 확장을 연 Salesforce 탭(설정 화면 포함) 인식 |

## 변경

데이터 처리 방식이 바뀌면 새 버전 공개 전에 이 페이지를 먼저 고칩니다.

## 문의

https://github.com/sonmit001/openView/issues 에 이슈를 남겨 주세요.
