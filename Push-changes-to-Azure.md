Push `master` branch to azure git repo

```
C:\Projects\Appx [master +0 ~1 -0]> git remote -v
azuregit        https://appx_deploy@appx.scm.azurewebsites.net:443/appx.git (fetch)
azuregit        https://appx_deploy@appx.scm.azurewebsites.net:443/appx.git (push)
github  https://github.com/fcmendoza/Appx.git (fetch)
github  https://github.com/fcmendoza/Appx.git (push)
C:\Projects\Appx [master +0 ~1 -0]> git push azuregit master
Counting objects: 30, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (28/28), done.
Writing objects: 100% (30/30), 4.55 KiB | 0 bytes/s, done.
Total 30 (delta 21), reused 0 (delta 0)
remote: Updating branch 'master'.
remote: Updating submodules.
remote: Preparing deployment for commit id '7fc5aae3c8'.
remote: Generating deployment script.
remote: Running deployment command...
remote: Handling .NET Web Application deployment.
remote: MSBuild auto-detection: using msbuild version '14.0' from 'D:\Program Files (x86)\MSBuild\14.0\bin'.
remote: All packages listed in packages.config are already installed.
remote:   DropboxApi -> D:\home\site\repository\DropboxApi\bin\Release\DropboxApi.dll
remote:   Kiwi.Markdown -> D:\home\site\repository\Kiwi.Markdown\bin\Release\Kiwi.Markdown.dll
remote:   AppexApi -> D:\home\site\repository\AppexApi\bin\AppexApi.dll
remote:   Transformed Web.config using D:\home\site\repository\AppexApi\Web.Release.config into obj\Release\TransformWeb
Config\transformed\Web.config.
remote:   Copying all files to temporary location below for package/publish:
remote:   D:\local\Temp\8d481d316ed86ed.
remote: .
remote: KuduSync.NET from: 'D:\local\Temp\8d481d316ed86ed' to: 'D:\home\site\wwwroot'
remote: Copying file: 'bin\AppexApi.dll'
remote: Copying file: 'bin\DropboxApi.dll'
remote: Copying file: 'bin\Kiwi.Markdown.dll'
remote: Copying file: 'Images\github.png'
remote: Copying file: 'Views\Notes\Index.cshtml'
remote: Copying file: 'Views\Notes\Local.cshtml'
remote: Copying file: 'Views\Resume\Index2.cshtml'
remote: Copying file: 'Views\Shared\_MarkdownLayout.cshtml'
remote: Finished successfully.
remote: Running post deployment command(s)...
remote: Deployment successful.
To https://appx_deploy@appx.scm.azurewebsites.net:443/appx.git
   5cd9177..7fc5aae  master -> master
C:\Projects\Appx [master +0 ~1 -0]>
git push azuregit master
```

![image](https://cloud.githubusercontent.com/assets/904058/24973723/b221b108-1f74-11e7-80fd-66fc89bd1f30.png)
