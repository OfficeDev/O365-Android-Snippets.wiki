1. In the [Azure management portal](https://manage.windowsazure.com), select the Active Directory tab and an Office 365 tenant.
1. Select the Applications tab and click the application that you want to configure.
1. In the permissions to other applications section, add the following permission: 
    1. Add the Office 365 Exchange Online application (1), and select the Read and write, Send mail as a user, Have full access to users' calendar, and Have full access to users' contacts permission (2). 
!["Office 365 Exchange Online permissions"](/readme-images/permissons-for-snippets-1.png )
    1. Add the Office 365 SharePoint Online application (3), and select the Edit or delete users' files permission (4)
!["Office 365 SharePoint Online permissions"](/readme-images/permissons-for-snippets-2.png )
    1. Add the Windows Azure Active Directory application (5), and select the Enable sign-on and read users' profiles permission (6)
!["Windows Azure Active Directory permissions"](/readme-images/permissons-for-snippets-3.png )

