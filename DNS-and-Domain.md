### Domain Names. DNS, CNAME, etc Stuff ###

* [How to Forward a GoDaddy Domain to Azure](http://candordeveloper.com/2013/04/16/how-to-forward-a-godaddy-domain-to-azure/)

* [Configuring a custom domain name for a Windows Azure web site](http://www.windowsazure.com/en-us/develop/net/common-tasks/custom-dns-web-site/)

* [Forward A Record in GoDaddy](http://stackoverflow.com/questions/5870638/how-do-i-to-forward-domain-com-to-www-domain-com-at-godaddy-for-s3-hosted-site)  
StackOverflow: Forward the Root Domain

```
1. Login to GoDaddy.com.
2. Click on My Account.
3. Click on the Domains product, and click the Launch button next to your domain.
4. In the Domain Information section you should see "Forwarding: Off". Click the Manage link next to it.
5. A Forwarding and Masking dialog box should come up. Under Forward DOMAIN.COM to enter "www.domain.com".
6. Click the OK button.
```

* [Wildcard Domain GoDaddy](http://stackoverflow.com/questions/9627613/heroku-wildcard-domains-with-godaddy)  
StarckOverflow: Wildcard Domains with GoDaddy

* [Is It Possible To Have a Root Domain - Azure](http://stackoverflow.com/questions/14941150/hosting-root-domain-mydomain-com-with-windows-azure-shared-website)  
StackOverflow: Hosting root domain (mydomain.com) with Windows Azure Shared Website

```sql
Step by step. This is working for me.
1 - In your DNS registrar create a CNAME record like following.
Name = awverify.mydomain.com
Value = awverify.mydomain.azurewebsites.net
TTL = 86400
2 - In Azure panel, add mydomain.com to your custom domains. It should show green check.
3 - Go back to your DNS registrar's web site and add an A Record for your custom domain using to IP provided to you by Microsoft in Azure Portal.
Name = mydomain.com
Value = 64.49.121.33
TTL = 7200
```

* [www.digwebinterface.com](http://www.digwebinterface.com/)  
Use this page to ping sites. This is the one recommended by the Azure article that explains how to configure website to use a custom domain name.

* [Configure Blogger custom domain](https://support.google.com/blogger/troubleshooter/1233381?hl=en#ts=1734117)  
How to point a blog on Blogger to your own domain.

### ASP.NET MVC Routing ###

I followed the instructions found in these two articles and they helped me configure Azure and GoDaddy to work together:

* [Custom route based on host name](http://stackoverflow.com/questions/278668/is-it-possible-to-make-an-asp-net-mvc-route-based-on-a-subdomain)
StackOverflow: Is it possible to make an ASP.NET MVC route based on a subdomain?

* [Custom Host Headers IIS Express](http://stackoverflow.com/questions/5338184/is-it-possible-to-use-custom-host-headers-bindings-with-iis7-express)
StackOverflow: Is it possible to use custom host headers / bindings with IIS7 Express?

