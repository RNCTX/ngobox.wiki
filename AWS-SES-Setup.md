You'll need two email addresses and an AWS account with SES (Simple Email Service) enabled to effectively use phpList. 

AWS is the most cost effective means of sending mass email for the first account that you'll use to send email to your list subscribers. The cost of using SES is, as of this writing, free for the first 62,000 emails every month and 10 cents per 1,000 emails above the 62,000. For receiving, it's free for every 1,000 emails received and 10 cents for every 1,000 emails received beyond the initial 1,000. This project obviously
encourages self-hosting your own tools, but for so few pennies to send email, it's not worth it to maintain your own email server. You're going to be hard-pressed to spend more than a dollar every month on sending email through SES. For that price, let Amazon deal with the spam blacklist hassles.

The second email account you need can be on gmail, yahoo, hotmail, whatever.  You need the second address to catch the bounces from your email lists, so that addresses which bounce back to you are automatically removed from the list after so many failures (by default, they're removed after 5 bounces). phpList deletes all of the messages from the bounce account when it checks them every day, so don't use a personal/business/organization address for bounce collection, use an account dedicated to that purpose. The account also needs pop access enabled, instructions for doing so are <a href="https://web.archive.org/web/20200511095540/https://support.office.com/en-us/article/pop-imap-and-smtp-settings-for-outlook-com-d088b986-291d-42b8-9564-9c414e2aa040" target="_blank">here<a> for Outlook and Hotmail, or <a href="https://web.archive.org/web/20200511095830/https://support.google.com/mail/answer/7104828?hl=en" target="_blank">here</a> for Gsuite/Gmail. AOL and Yahoo enable pop access automatically, so you don't have to do anything on those services to use them for a bounce address.

You have to submit a support ticket for Amazon to lift the default restrictions on a new account if you've never used SES before. They restrict new accounts from using the service to avoid having bots sign up for their service to send spam messages.  Instructions for getting your account free of the SES 'sandbox' are detailed <a href="https://web.archive.org/web/20200426202740/https://docs.aws.amazon.com/ses/latest/DeveloperGuide/request-production-access.html" target="_blank">here</a>.


Do this first: presumably you do not pay AWS for a support contract, so your requests as a brand new/non-paying customer are on the bottom of the list. It's not uncommon for them to take a day or two to get to your support request.

*How much should I ask for in the new limits?*

My personal account has a limit of 14 emails per second (50,000 emails per day). I'd ask for something between 10 and 20 emails per second (there are 3600 seconds in a 24
hour period).  You'll struggle to send faster than that from a single server anyway, and if you're reading this I assume you don't have a list of 50,000 people to email yet.

# But wait there's more...

While you're setting all of this up, you should enable SES's "mail from domain" feature to comply with SPF.  It will greatly improve your email deliverability (aka not getting caught in Gmail's automatic spam filter). AWS has documentation on this <a href="
https://web.archive.org/web/20200511213325/https://docs.aws.amazon.com/ses/latest/DeveloperGuide/mail-from.html" target="_blank">here</a>.

A complete "custom from domain" setup with SPF enabled should read like this in the AWS SES console...

![img](https://i.imgur.com/mX5dOpI.png)

# But I use Gsuite since it's free for non-profits!  Therefore google is already my MX record in my DNS...

You should use free Gsuite for non-profits, it's a no-brainer.  All you need to do is put the amazon "custom mail from" domain as a lower priority than Google's mail servers. Presumably you have something like this in your DNS records for Gsuite email delivery...

![img](https://i.imgur.com/SKlB6lq.png)

...so what you can do is leave those at priority 1, 5, and 10, and then add the "mail.mydomain.com" custom mail domain that AWS SES gave you as priority 20. By doing so, mail *delivery* will hit all of the Gmail/Gsuite servers first, but the "custom from domain" from AWS will still exist in your DNS records to verify SPF.

See [this wiki page](https://github.com/RNCTX/ngobox/wiki/A-complete-DNS-example) for a complete DNS example on all of this stuff.