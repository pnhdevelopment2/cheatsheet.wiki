Some guides:
- HTML Email (in Gmail) - https://www.youtube.com/watch?v=ZSSqsEVsChc
- Guide to Creating an HTML Email - ttps://blog.hubspot.com/marketing/html-email
-  Guide to Create Your Own HTML Email - https://email.uplers.com/blog/step-step-guide-create-html-email/
- HTML Email Basics (mailchimp)- https://templates.mailchimp.com/getting-started/html-email-basics
- Sample email templates - https://www.canva.com/newsletters/templates/email
- Responsive HTML Email Templates (tutorial) - https://www.youtube.com/watch?v=_G5OuTmuU0Q
- How to Code HTML Emails for Any Device - https://www.campaignmonitor.com/dev-resources/guides/coding-html-emails/
- HTML Email tutorial - https://webdesign.tutsplus.com/articles/build-an-html-email-template-from-scratch--webdesign-12770
- Most popular email clients: https://www.litmus.com/blog/email-client-market-share-february-2022/
- HTML Email (in Mac Mail) - https://www.youtube.com/watch?v=778racQXsdo
- HTML Email Signature (in Mac Mail) - https://www.youtube.com/watch?v=L64dVa2TTXc

Things to keep in mind:
- In email clients, a css preprocessor is used to remove all javascript and css that isnt inline (used a security feature to stop unwanted code running when an email is opened). Therefore, all css in html emails must be inlined.
- Need to use an absolute url when including images or gifs
HTML emails can't use divs, must use tables, though some email clients are becoming better at handling divs; need to use inline CSS.

## Free Email Service Providers (ESPs)

Features to look for in an ESP:

- Advanced Features - When running a small business, advanced email features such as the ability to recall sent messages or schedule tasks within email can be important. Which advanced features are most important depends on your unique business needs.
- Ease of Use - As your business grows, more of your staff members need to create and use email accounts. Reduce staff training time by selecting an email service provider that's easy to use.
- Spam Filter - Spam messages are a huge time waster. You don't want to spend your valuable time reading them. That's why you want an email service that has a system in place to detect and filter out inbox spam.

Free ESPs:

- Gmail - Best Free Email Service Provider
- Outlook.com - Another Top, Free Email Provider

## Email protocols

There are three major email protocols: POP3, IMAP, and Exchange

## Email service providers

There are two main types of email service providers: email clients and webmail.

- Email clients: software applications that you install onto the computer
- Webmail: Webmail is a form of email you access exclusively from the internet, and therefore exists primarily on the cloud rather than your computer.

## Inspiration - email newsletters

- https://venngage.com/blog/email-newsletter-templates
- http://email-gallery.com/
- https://reallygoodemails.com/
- https://www.canva.com/learn/best-email-designs/
- http://htmlemailgallery.com/
- http://htmlemaildesigns.com/
- https://www.pinterest.com.au/curatedemail/email-design-inspiration/?autologin=true
- https://uxplanet.org/16-best-email-design-examples-acf0df3a3908
- https://reallygoodemails.com/
- https://www.campaignmonitor.com/best-email-marketing-campaigns/
- https://www.pinterest.com.au/search/pins/?q=email%20design


## mjml

See:

- https://mjml.io/documentation
- https://mjml.io/try-it-live
- https://mjml.io/
- https://mjmlio.github.io/mjml-app/
- https://github.com/mjmlio/mjml
- https://mjml.io/templates

- The app can also be integrated with a free Mailjet account, which allows you to send test emails immediately to yourself.

## Send out test emails

- https://putsmail.com/

## Campaign Monitor

Campaign Monitor offers an easy-to-use online template builder. You can add dynamic information, such as the customer's name.

See https://www.campaignmonitor.com

## Email skeleton:

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8"/>
<meta name="format-detection" content="telephone=no"> 
<meta name="viewport" content="width=device-width; initial-scale=1.0; maximum-scale=1.0; user-scalable=no;">
<meta http-equiv="X-UA-Compatible" content="IE=9; IE=8; IE=7; IE=EDGE" />

    <title>Page title</title>

    <style>
@import url(http://fonts.googleapis.com/css?family=Roboto:300); /*Calling our web font*/

/* Some resets and issue fixes */
#outlook a { padding:0; }
body{ width:100% !important; -webkit-text; size-adjust:100%; -ms-text-size-adjust:100%; margin:0; padding:0; }     
.ReadMsgBody { width: 100%; }
.ExternalClass {width:100%;} 
.backgroundTable {margin:0 auto; padding:0; width:100%;!important;} 
table td {border-collapse: collapse;}
.ExternalClass * {line-height: 115%;}           
/* End reset */


/* These are our tablet/medium screen media queries */
@media screen and (max-width: 630px){

    /* Display block allows us to stack elements */                      
    *[class="mobile-column"] {display: block;} 

    /* Some more stacking elements */
    *[class="mob-column"] {float: none !important;width: 100% !important;}     

    /* Hide stuff */
    *[class="hide"] {display:none !important;}          

    /* This sets elements to 100% width and fixes the height issues too, a god send */
    *[class="100p"] {width:100% !important; height:auto !important;}                    

    /* For the 2x2 stack */         
    *[class="condensed"] {padding-bottom:40px !important; display: block;}

    /* Centers content on mobile */
    *[class="center"] {text-align:center !important; width:100% !important; height:auto !important;}            

    /* 100percent width section with 20px padding */
    *[class="100pad"] {width:100% !important; padding:20px;} 

    /* 100percent width section with 20px padding left & right */
    *[class="100padleftright"] {width:100% !important; padding:0 20px 0 20px;} 

    /* 100percent width section with 20px padding top & bottom */
    *[class="100padtopbottom"] {width:100% !important; padding:20px 0px 20px 0px;} 
}

</style>


</head>

<body style="padding:0; margin:0">

<table border="0" cellpadding="0" cellspacing="0" style="margin: 0; padding: 0" width="100%">
    <tr>
        <td align="center" valign="top">

        </td>
    </tr>
</table>

</body>
</html>
```

## Differences between email clients

How an HTML email displays can vary radically from inbox to inbox. See:

- https://www.campaignmonitor.com/css/media-queries/media/

Not all email client support media queries. See:

- https://litmus.com/community/learning/49-which-mobile-email-clients-support-media-queries

The most notable problem for designers is the lack of media query support in Outlook.com. Outlook.com strips media queries, so normally responsive emails will be displayed in their desktop layout when viewed on a mobile device with Outlook.com. Fluid layouts still render, which could be a good alternative if you have a large portion of subscribers opening in Outlook.com.

## Styling ALT Text
```
<img src="logo.jpg" width="400" height="149" alt="Litmus" style="font-family: Georgia; color: #697c52; font-style: italic; font-size: 30px;">
```

## Responsive Text Size
```
<style type="text/css">
  .bodyContent{
    color:#505050;
    font-family:Helvetica, Arial, sans-serif;
    font-size:14px;
    line-height:125%;
  }

  @media only screen and (max-width: 480px){
    .bodyContent{font-size:16px !important;}
  }
</style>
```

## Media Queries and Inline Styles

So, the email’s normal CSS needs to be inlined and the media query CSS needs to override those styles once its triggered.

Because inline styles have the highest specificity in the cascade, it’s necessary for every media query style rule you write needs to be marked with a !important declaration:
```
<style type="text/css">
    .standardCSS{
        color:#505050;
        font-size:15px;
    }

    @media only screen and (max-width:480px){
        .mediaQueryCSS{
            color:#CCCCCC !important;
            font-size:20px !important;
        }
    }
</style>
```
You can leave the media query styles in the of your email, as clients that support media queries don’t strip out the or <style> areas.

## Responsive Captioned Images

See https://templates.mailchimp.com/development/responsive-email/responsive-captioned-images/

## Responsive Layouts

See https://templates.mailchimp.com/development/responsive-email/layout-manipulation/

## Fluid Images
```
<img src="" alt="" height="" width="" class="emailImage" />
<style type="text/css">
    @media only screen and (max-width: 480px){
        .emailImage{
            height:auto !important;
            max-width:600px !important;
            width: 100% !important;
        }
    }
</style>
```

## Adaptive Buttons
```
<table border="0" cellpadding="0" cellspacing="0" class="emailButton" style="border-radius:3px; background-color:#6DC6DD;">
  <tr>
    <td align="center" valign="middle" class="emailButtonContent" style="padding-top:15px; padding-right:30px; padding-bottom:15px; padding-left:30px;">
      <a href="..." target="_blank" style="color:#FFFFFF; font-family:Helvetica, Arial, sans-serif; font-size:16px; font-weight:bold; text-decoration:none;">Buy Now</a>
    </td>
  </tr>
</table>


<style type="text/css">
  @media only screen and (max-width: 480px){
    .emailButton{
      max-width:600px !important;
      width:100% !important;
    }

    .emailButton a{
      display:block !important;
      font-size:18px !important;
    }
  }
</style>
```

## Responsive footer links
```
<table border="0" cellpadding="0" cellspacing="0" width="100%" id="emailFooter">
    <tr>
        <td align="center" valign="top" class="footerContent" style="padding-bottom:15px;">
            &copy; 2013 EmailCo, All Rights Reserved.
            <br />
            123 Atlantic Ave. &bull; Atlanta, GA 30318 USA
        </td>
    </tr>
    <tr>
        <td align="center" valign="top">
            <table border="0" cellpadding="5" cellspacing="0" id="utilityLink">
                <tr>
                    <td valign="top" class="utilityLinkContent">
                        <a href="..." target="_blank">View in Browser</a>
                    </td>
                    <td valign="top" class="utilityLinkContent">
                        <a href="..." target="_blank">Terms of Use</a>
                    </td>
                    <td valign="top" class="utilityLinkContent">
                        <a href="..." target="_blank">Privacy Policy</a>
                    </td>
                    <td valign="top" class="utilityLinkContent">
                        <a href="..." target="_blank">Unsubscribe</a>
                    </td>
                </tr>
            </table>
        </td>
    </tr>
</table>


<style type="text/css">
    .footerContent, .utilityLinkContent{
        color:#606060;
        font-family:Helvetica, Arial, sans-serif;
        font-size:13px;
        line-height:125%;
    }

    .footerContent a, .utilityLinkContent a{
        color:#6DC6DD;
    }
</style>
<style type="text/css">
    @media only screen and (max-width: 480px){
        #utilityLink{
            max-width:600px !important;
            width:100% !important;
        }

    .utilityLinkContent{
            background-color:#E1E1E1 !important;
            border-bottom:10px solid #FFFFFF;
            display:block !important;
            font-size:15px !important;
            padding:15px 0 !important;
            text-align:center !important;
            width:100% !important;
        }

        .utilityLinkContent a{
            color:#606060 !important;
            display:block !important;
            text-decoration:none !important;
        }
    }
</style>
```

## High-definition Images

High pixel density displays are ubiquitous among newer devices, both mobile and not. There’s no denying that these new displays are gorgeous, but they’re not without fault: high-density displays can make images look fuzzy.

The reason is an increase in display PPI, or Pixels Per Inch, the measurement of the number of pixels spread across an inch of screen space. As displays get better and better, this number climbs higher

The increased definition makes the small images that are common across the web — icons, logos, etc. — look fuzzy and unfocused:

There are several solutions for websites, and a pretty simple one that works well for email; by doubling the size of an image, then constraining its width with the height and width attributes on the img tag, you can serve an image that maintains its sharpness when viewed on new device screens:

<img src="img/photo_800x800.jpg" height="400" width="400" />

## Foundation for emails

See: https://foundation.zurb.com/emails.html

## Some points on responsive email design

See: https://webdesign.tutsplus.com/articles/creating-a-simple-responsive-html-email--webdesign-12978

## Responsive email design best practices

- Stick to a single column layout. Less shifting and moving makes it easier for your audience to read your content.
- At minimum, use 13- or 14-pt font for the body text and no smaller than 20-pt for the titles. This will make your email much more readable on a small screen.
- Place your most important call to action or your most important information “above the fold”. This is a term borrowed from print journalism that means you want your most important content readily available without making your audience scroll to find it.
- Avoid using hyperlinks and especially avoid cluttering several hyperlinks together. We’ve all tried to tap one link in an email, only to accidentally select another that’s situated very close to the original. Use big, tappable button instead.
- Use smaller, responsive images (or use images at 2x for retina screens) and make sure to use alt tags in case an email client doesn’t load your images. This is also a best practice for accessibility.
- Test your email. Use a service like Litmus or Email on Acid to see how your email will appear in your audience’s inboxes. This is a quick and easy way to avoid an embarrassing error. Don’t forget: once that email is sent, you can’t take it back

## CSS inliners

- https://putsmail.com/inliner
- https://foundation.zurb.com/emails/inliner-v2.html

## Responsive column
```
<!DOCTYPE html>
<html>
<head>
<style>
table, th, td {
  /* border: 1px solid black; */
  border: none;
}
  
  @media only screen and (max-width: 480px){
    td{
      display: block;
      width: 100% !important;
    }
    
    .verticalDivider{
      display:none !important;
    }
    
  }
  
  @media only screen and (max-width: 480px){
    .horizontalDivider{
      display: inline-block !important;
    }
  }
</style>
</head>
<body>

<table width="100%" >
  <tr>
    <td width="50%">
      <img src="https://via.placeholder.com/150" alt="" width="100%">
    </td>
    <td class="verticalDivider" style="padding:10px">
      <img src="https://via.placeholder.com/1x50/000" alt="">
    </td>
    <td class="horizontalDivider" style="display:none; text-align:center; padding-bottom: 10px">
      <img src="https://via.placeholder.com/50x1/000" alt="">
    </td>
    <td width="50%">
      <img src="https://via.placeholder.com/150" alt="" width="100%">
    </td>
  </tr>
</table>

</body>
</html>
```


