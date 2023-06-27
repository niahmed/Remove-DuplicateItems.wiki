Welcome to the Remove-DuplicateItems wiki!

https://eightwone.com/2013/06/21/removing-duplicate-items-from-a-mailbox/
https://github.com/michelderooij/Remove-DuplicateItems
https://www.michev.info/blog/post/3180/exchange-api-permissions-missing
https://www.alitajran.com/exchange-online-certificate-based-authentication/

Sample:
.\Remove-DuplicateItems.ps1 -Identity user@contoso.com -Type Mail -Impersonation -DeleteMode MoveToDeletedItems -Mode Full -Verbose -TenantId (TenantId) -ClientId (ClientId) -CertificateFile "C:\path_to_cert\Contoso_EXOUnattendedCert.pfx" -CertificatePassword $(ConvertTo-SecureString -String "Password" -AsPlainText -Force) -Report -WhatIf:$true