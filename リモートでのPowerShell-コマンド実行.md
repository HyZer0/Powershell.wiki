#### 接続が可能なホストにてPowerShell を起動し、以下のコマンドを実行することでリモートで各ホストへのコマンド実行が可能

* 対象のコンピュータ名を表示させる
```
Invoke-Command -ComputerName ${HOGE} -ScriptBlock {Get-UICulture}
```
* 対象のコンピュータ名を表示させる（複数選択の場合）
```
Invoke-Command -ComputerName ${HOGE}, ${HOGE}, ${HOGE} -ScriptBlock {Get-UICulture}
```
* ドメインに参加しているコンピュータ名とIPアドレス一覧を表示
```
Get-ADComputer -Filter * -Properties IPv4Address | Sort-Object | FT Name, DNSHostName, IPv4Address
```

- - -

* フォルダを作成
```
Invoke-Command -ComputerName ${HOGE} -ScriptBlock {New-Item C:\XXXXX\XXXXXX -ItemType Directory}
```
* フォルダに隠し属性（Hidden）を付ける
```
Invoke-Command -ComputerName ${HOGE} -ScriptBlock {Set-ItemProperty -path "C:\XXXXX\XXXXX" -name Attributes -value "Hidden"}
```
* フォルダを削除
```
Invoke-Command -ComputerName ${HOGE} -ScriptBlock {Remove-Item C:\XXXXX}
```
* 非表示フォルダの削除
```
Invoke-Command -ComputerName ${HOGE} -ScriptBlock {Remove-Item C:\XXXXX -Force}
```

- - -

* gpupdate の実行
```
Invoke-Command -ComputerName ${HOGE} -ScriptBlock {gpupdate /Force}
```
* service の再起動
```
Invoke-Command -ComputerName ${HOGE} -ScriptBlock {Restart-Service -Name nxlog}
```