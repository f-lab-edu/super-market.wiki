## API 목록
- [🔐 Auth](#-auth)
- [👥 Route](#-route)


## 🔐 Auth
<table>
<thead>
<tr>
<th>HttpStatusCode</th>
<th>code</th>
<th>message</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>400</td>
<td>AUTH-ERROR-001</td>
<td>계정 정보가 없습니다. 아이디, 비밀번호를 확인해주세요.</td>
<td>로그인 시점에 입력된 계정 정보를 통해 아무런 값이 조회되지 않는 경우</td>
</tr>
<tr>
<td>400</td>
<td>AUTH-ERROR-002</td>
<td>이미 존재하는 회원 ID입니다.</td>
<td>회원가입 시점에 존재하는 회원 ID를 입력했을 경우</td>
</tr>
</tbody>
</table>
