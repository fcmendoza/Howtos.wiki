## Move or Host Domain in Route53

Tecnically speaking it seems it should be "How to forward a domain that is currently registered (in a registar like GoDaddy) to Route53".

What we're going to do here is link a custom domain like coolsite.com registerd in GoDaddy to an S3 bucket.

This youtube video was very helpful: https://www.youtube.com/watch?v=L7kqlkvllv0

### Create S3 Bucket

Create a www.coolsite.com bucket in S3 -- that is, `www.` and the domain name `coolsite.com` in this case.

Make sure the bucket is enabled for _Static website hosting_ and that it can be accessed ok. E.g.: http://www.coolsite.com.s3-website-us-west-1.amazonaws.com should work.

### Route 53 Setup

In AWS go to Route 53 and then to *DNS Management*. -- By the way this is the short description of what we do under DNS Management:

>If you already have a domain name, such as example.com, Route 53 can tell the Domain Name System (DNS) where on the Internet to find web servers, mail servers, and other resources for your domain. 

> Amazon Route 53 is an authoritative Domain Name System (DNS) service. DNS is the system that translates human-readable domain names (example.com) into IP addresses (192.0.2.0). With authoritative name servers in data centers all over the world, Route 53 is reliable, scalable, and fast.

Create a Hosted Zone and set the _Domain Name_ as `coolsite.com`. Then make a note of the .com and .org values from the list under the NS entry (it will look something like ns-484.awsdns-60.com and ns-1440.awsdns-52.org).

Create a Record Set

1. Click on Create Record Set button
2. Set `www` for Name. Type must be `A - IPv4 address`
3. Choose `Yes` for Alias
4. In the Alias Target drop-down the `www.coolsite.com` bucket should be listed. Choose that one.

### GoDaddy Setup

In GoDaddy go to My Domains page, e.g.: https://dcc.godaddy.com/domains/?refresh=true

Then go to _DNS Management_ for the domain name in question (e.g.: https://dcc.godaddy.com/manage/COLLSITE.COM/dns) and change the Nameservers with the ones from Route 53. This will effectively make Route 53 the new DNS manager for `coolsite.com` and the next time you load the _DNS Management_ page you'll see the following message under _Records_"

>We can't display your DNS information because your nameservers aren't managed by us.

![DNS Management](https://user-images.githubusercontent.com/904058/49349306-e1c5de80-f65e-11e8-83ca-80e3d4dd25d5.png)

## Apendix A - Current Nameservers used by GoDaddy

Currently this is at the bottom of the page in _My Domains_ -> _DNS Managment_ (e.g.: https://dcc.godaddy.com/manage/COOLSITE.COM/dns)
```
Last updated 1/2/2014 10:30 AM
Using default nameservers 

Nameserver
ns05.domaincontrol.com
ns06.domaincontrol.com
```

## Old Stuff

This is from previous work done for Azure and GoDaddy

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