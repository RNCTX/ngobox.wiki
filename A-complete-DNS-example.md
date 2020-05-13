Here's a complete DNS example for all of these things that you can use as a checklist when setting up your own server. Beyond what was there before for your existing website, you should have...

1) A CAA record (grants permission for the listed SSL certificate authorities to issue SSL keys for your site(s). As shown below, you can have more than one if you need more than one, if for instance you use multiple different cloud services. We're using <a href="https://letsencrypt.org/" target="_blank">Letsencrypt</a> for their free SSL certificate service so you need that one listed at least.  If you have other sites/services using certificates from different authorities, add more CAA records.

![img](https://i.imgur.com/Bkp9hoq.png)

![img](https://i.imgur.com/nXo1Y8N.png)

2) An A record for the server you're setting up (says "a server lives at this IP address with this name")

![img](https://i.imgur.com/CG6gSAw.png)

3) A TXT record with your dmarc info, note the underscore _ preceding dmarc (who to notify if a remote server is quarantining or blocking your email, this email must be a working address)

![img](https://i.imgur.com/ivpPoyJ.png)

4) The three CNAME records that AWS SES gave you to set up for DKIM (verifies that the domain email came from is in fact authorized to send mail on that domain's behalf. Prevents people from imitating the domain names of others by sending out fake emails)

![img](https://i.imgur.com/jWMqmpE.png)

![img](https://i.imgur.com/goF9gnG.png)

![img](https://i.imgur.com/yHJSimB.png)

5) The verification TXT record AWS SES gave you, note the underscore _ preceding amazonses, to put in to verify that you own the domain you're trying to send mail for (if your DNS is somewhere other than AWS Route53, if you are using Route53 on AWS for your DNS you won't have to have this one)

![img](https://i.imgur.com/QsuPfbt.png)

6) The TXT record for SPF that AWS SES gave as an example to comply with SPF verification (says mail from amazonses.com should be considered valid for mail.yourdomain.net, because amazonses.com is authorized to send your mail)

![img](https://i.imgur.com/KbXgpJB.png)

7) The "feedback" MX record that AWS SES gave you for your "custom mail from domain."  If you are using Gsuite or Outlook.com or some other service for your email accounts, you can just put this in as a lower priority than your primary mail service's MX records.  Gsuite tells you to put theirs at 1, 5, and 10, so putting the AWS SES one at 20 will ensure that incoming mail goes to Google's servers first.  A higher number is lower priority.

![img](https://i.imgur.com/6o0TKjb.png)

8) The multiple MX servers your incoming mail service gave you to use for your primary mail sending/receiving...

![img](https://i.imgur.com/tFHfOxu.png)

![img](https://i.imgur.com/JqJLv7V.png)

![img](https://i.imgur.com/42W7aat.png)

Once all of these are set up correctly, log in to your phpList admin panel, go to a new campaign, and send a test email to [Mail-Tester](https://www.mail-tester.com/). You should pass with flying colors.