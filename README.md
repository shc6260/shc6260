<h1>신희찬 <sub>· C# / .NET Windows Developer</sub></h1>

<p>C# / .NET 기반 Windows 애플리케이션 개발자입니다.</p>

<p>
<a href="https://app.notion.com/p/3db8fd347f7f81c3867ae82bfad8f2bb?pvs=204"><strong><ins>개발·프로젝트 노트</ins></strong></a>
&nbsp; · &nbsp;
<a href="https://app.notion.com/p/2938fd347f7f8014aa1be2f7dcc1f5df?pvs=204"><strong><ins>포트폴리오</ins></strong></a>
</p>

<h3>🛠 Tech Stack</h3>

<p>
  <img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square" alt="C#">
  <img src="https://img.shields.io/badge/WPF-512BD4?style=flat-square" alt="WPF">
  <img src="https://img.shields.io/badge/.NET-512BD4?style=flat-square" alt=".NET">
  <img src="https://img.shields.io/badge/MVVM-512BD4?style=flat-square" alt="MVVM">
</p>
<p>
  <img src="https://img.shields.io/badge/WinForms-0078D4?style=flat-square" alt="WinForms">
  <img src="https://img.shields.io/badge/DevExpress-FF7200?style=flat-square" alt="DevExpress">
  <img src="https://img.shields.io/badge/MSSQL-CC2927?style=flat-square" alt="MSSQL">
  <img src="https://img.shields.io/badge/WCF-0078D4?style=flat-square" alt="WCF">
</p>

<br>

<h2>🤖 Developer Tools · AI</h2>

<table>
<tr>
<td width="100%" valign="top">
<h3><a href="https://github.com/shc6260/SourceTrail">SourceTrail MCP</a></h3>
<hr>
<p>레거시 업무 시스템의 수정 요청은 "접수 저장 로직을 확인해 달라"처럼 업무 동작으로 시작하지만, 실제 코드는 화면 이벤트·WCF 프록시와 서버 구현·생성된 TableAdapter·저장 프로시저에 흩어져 있습니다. AI가 문자열 검색으로 조사하면 같은 이름의 후보를 반복해서 읽느라 입력량이 늘고, 중요한 DB 호출을 놓치기도 합니다.</p>
<p>SourceTrail은 코드의 직접 호출 관계를 미리 분석해 저장해 두고, AI가 반복 검색 대신 저장된 관계를 한 단계씩 조회하게 하는 MCP 서버입니다. Roslyn·ScriptDom 정적 분석으로 화면 이벤트에서 서비스, DB 명령, SQL 정의까지 파일·줄 근거와 함께 찾습니다.</p>
<p>같은 조사 질문 9유형에서 직접 검색보다 30% 빨랐고, 필수 근거는 모두 찾았습니다. Claude Code·Codex 플러그인으로 설치합니다.</p>
<p>🔗 <a href="https://github.com/shc6260/SourceTrail">저장소 보기 →</a></p>
<p>
<img src="https://img.shields.io/badge/C%23-4285F4?style=flat-square" alt="C#">
<img src="https://img.shields.io/badge/Roslyn-4285F4?style=flat-square" alt="Roslyn">
<img src="https://img.shields.io/badge/MCP-4285F4?style=flat-square" alt="MCP">
<img src="https://img.shields.io/badge/SQL-4285F4?style=flat-square" alt="SQL">
<img src="https://img.shields.io/badge/.NET-4285F4?style=flat-square" alt=".NET">
</p>
</td>
</tr>
</table>

<table>
<tr>
<td width="100%" valign="top">
<h3><a href="https://github.com/shc6260/CommitMineSweeper">CommitMineSweeper</a></h3>
<hr>
<p>AI는 확률에 기반해 코드를 생성합니다. 그럴듯한 코드도 요구사항을 놓치거나 기존 동작에 예상치 못한 영향을 줄 수 있습니다.</p>
<p>CommitMineSweeper는 잘못된 변경이 반영되는 일을 줄이기 위해 만든 WPF 앱입니다. SVN 커밋 전에 변경 코드와 관련 사용처를 검토하고, 문제 지적과 확인 질문을 해당 변경 줄에 보여줘 개발자가 근거를 보고 최종 판단할 수 있게 돕습니다.</p>
<p>🔗 <a href="https://github.com/shc6260/CommitMineSweeper">저장소 보기 →</a></p>
<p>
<img src="https://img.shields.io/badge/C%23-4285F4?style=flat-square" alt="C#">
<img src="https://img.shields.io/badge/WPF-4285F4?style=flat-square" alt="WPF">
<img src="https://img.shields.io/badge/MVVM-4285F4?style=flat-square" alt="MVVM">
<img src="https://img.shields.io/badge/SVN-4285F4?style=flat-square" alt="SVN">
<img src="https://img.shields.io/badge/Codex_CLI-4285F4?style=flat-square" alt="Codex CLI">
</p>
</td>
</tr>
</table>

<table>
<tr>
<td width="100%" valign="top"><h3><a href="https://github.com/shc6260/CurrentPageLens">CurrentPageLens</a></h3>
<hr>
<p>Chrome Built-in AI를 활용해 현재 웹페이지를 로컬에서 분석하는 확장 프로그램.</p>
<p>텍스트·이미지 분석, 질문과 프리셋, 원문 근거 연결 및 JSON 내보내기를 지원합니다.</p>
<p>🔗 <a href="https://github.com/shc6260/CurrentPageLens">저장소 보기 →</a></p>
<p>
<img src="https://img.shields.io/badge/Chrome_Extension-4285F4?style=flat-square" alt="Chrome Extension">
<img src="https://img.shields.io/badge/Local_AI-4285F4?style=flat-square" alt="Local AI">
<img src="https://img.shields.io/badge/Side_Panel-4285F4?style=flat-square" alt="Side Panel">
</p>
</td>
</tr>
</table>

<br>

<h2>🖥 Windows Applications</h2>

<table>
<tr>
<td width="100%" valign="top">
<h3><a href="https://github.com/shc6260/GroupCalendarClient">Group Calendar · Client</a></h3>
<hr>
<p>일기와 일정 관리를 위한 C# / WPF 그룹 캘린더 클라이언트.</p>
<p>CommunityToolkit.Mvvm 기반 MVVM 구조와 MSSQL·Dapper를 사용하는 데스크톱 클라이언트.</p>
<p>🔗 <a href="https://github.com/shc6260/GroupCalendarClient">GroupCalendarClient</a></p>
<p><img src="https://img.shields.io/badge/C%23-4285F4?style=flat-square" alt="C#">
<img src="https://img.shields.io/badge/WPF-4285F4?style=flat-square" alt="WPF">
<img src="https://img.shields.io/badge/MVVM-4285F4?style=flat-square" alt="MVVM">
<img src="https://img.shields.io/badge/MSSQL-4285F4?style=flat-square" alt="MSSQL">
<img src="https://img.shields.io/badge/Dapper-4285F4?style=flat-square" alt="Dapper"></p>
<p>관련 서버: <a href="https://github.com/shc6260/GroupCalendarWebServer">Web</a> · <a href="https://github.com/shc6260/GroupCalendarWas">API</a></p>
</td>
</tr>
</table>

<table>
<tr>
<td width="100%" valign="top">
<h3><a href="https://github.com/shc6260/HospitalManagementToyProject">HospitalManagementToyProject</a></h3>
<hr>
<p>환자·접수·검사 업무를 다루는 C# / WinForms 병원 관리 토이 프로젝트.</p>
<p>환자 검색·등록, 접수, 검사·검사 항목, 검사자·장비 관리 화면을 구성하고, MVP 구조와 Dapper 기반 프로시저 호출을 적용합니다.</p>
<p>🔗 <a href="https://github.com/shc6260/HospitalManagementToyProject">저장소 보기 →</a></p>
<p><img src="https://img.shields.io/badge/C%23-4285F4?style=flat-square" alt="C#">
<img src="https://img.shields.io/badge/WinForms-4285F4?style=flat-square" alt="WinForms">
<img src="https://img.shields.io/badge/DevExpress-4285F4?style=flat-square" alt="DevExpress">
<img src="https://img.shields.io/badge/.NET_Framework_4.7.2-4285F4?style=flat-square" alt=".NET Framework 4.7.2">
<img src="https://img.shields.io/badge/MVP-4285F4?style=flat-square" alt="MVP">
<img src="https://img.shields.io/badge/Dapper-4285F4?style=flat-square" alt="Dapper"></p>
</td>
</tr>
</table>

<table>
<tr>
<td width="100%" valign="top">
<h3><a href="https://github.com/shc6260/end_project">OneHandPlayer · end_project</a></h3>
<hr>
<p>마우스 중심의 조작과 영상 관리를 위한 C# / WPF 미디어 플레이어 졸업작품.</p>
<p>영상 재생, 폴더별 영상 목록, 검색·평점·정렬, 구간 북마크와 썸네일 기능을 제공합니다.</p>
<p>🔗 <a href="https://github.com/shc6260/end_project">저장소 보기 →</a></p>
<p>
<img src="https://img.shields.io/badge/C%23-4285F4?style=flat-square" alt="C#">
<img src="https://img.shields.io/badge/WPF-4285F4?style=flat-square" alt="WPF">
<img src="https://img.shields.io/badge/Media_Player-4285F4?style=flat-square" alt="Media Player">
</p>
</td>
</tr>
</table>

<br>

<h2>🌐 Backend · Learning</h2>

<table>
<tr>
<td width="100%" valign="top">
<h3>Group Calendar · Server</h3>
<hr>
<p>Group Calendar 프로젝트의 Spring Boot 웹 화면과 API 서버.</p>
<p>🔗 <a href="https://github.com/shc6260/GroupCalendarWebServer">GroupCalendarWebServer</a> · 웹 화면</p>
<p><img src="https://img.shields.io/badge/Java_21-4285F4?style=flat-square" alt="Java 21">
<img src="https://img.shields.io/badge/Spring_Boot-4285F4?style=flat-square" alt="Spring Boot">
<img src="https://img.shields.io/badge/Spring_MVC-4285F4?style=flat-square" alt="Spring MVC">
<img src="https://img.shields.io/badge/Thymeleaf-4285F4?style=flat-square" alt="Thymeleaf">
<img src="https://img.shields.io/badge/Gradle-4285F4?style=flat-square" alt="Gradle"></p>
<p>🔗 <a href="https://github.com/shc6260/GroupCalendarWas">GroupCalendarWas</a> · API 서버</p>
<p><img src="https://img.shields.io/badge/Java_21-4285F4?style=flat-square" alt="Java 21">
<img src="https://img.shields.io/badge/Spring_Boot-4285F4?style=flat-square" alt="Spring Boot">
<img src="https://img.shields.io/badge/Spring_Data_JPA-4285F4?style=flat-square" alt="Spring Data JPA">
<img src="https://img.shields.io/badge/H2-4285F4?style=flat-square" alt="H2">
<img src="https://img.shields.io/badge/Gradle-4285F4?style=flat-square" alt="Gradle"></p>
<p>관련 클라이언트: <a href="https://github.com/shc6260/GroupCalendarClient">GroupCalendarClient · WPF</a></p>
</td>
</tr>
</table>

<br>

<h3>📚 Study</h3>

<p>🔗 <a href="https://github.com/shc6260/Study">Study</a></p>
