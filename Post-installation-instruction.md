**This section gives mandatory configuration steps to be able to use ProcessMaker with GLPI via the plugin.**

As integration of ProcessMaker into GLPI is based on iFrames, we need to set some configuration in authorize iFrame cross domain JavaScripts calls. See explanations here: <http://madskristensen.net/post/iframe-cross-domain-javascript-calls>.

Note: below, DOMAIN_NAME must be replaced by your own domain (ex: if GLPI server name is `glpi.domain.com` and ProcessMaker server is `pm.domain.com`, then set DOMAIN_NAME as `domain.com`).
To do this wee need to:

1. Set HTTP Response header to both sites to 'Access-Control-Allow-Origin=DOMAIN_NAME'.
1. Configure outbound rewrite rules to GLPI web site 
1. Configure outbound rewrite rules to ProcessMaker web site.  

GLPI web.config file sample:

<pre>&lt;?xml version="1.0" encoding="UTF-8"?>
&lt;configuration>
    &lt;system.webServer>
        &lt;rewrite>
	&lt;outboundRules>
                &lt;rule name="Add js document.domain when head" preCondition="isHTML" enabled="true" patternSyntax="ExactMatch" stopProcessing="false">
                    &lt;match filterByTags="None" pattern="&lt;head>" />
                    &lt;conditions logicalGrouping="MatchAll" trackAllCaptures="true" />
                    &lt;action type="Rewrite" value="&lt;head>&lt;script type='text/javascript'>document.domain='DOMAIN_NAME';&lt;/script>" />
                &lt;/rule>
                &lt;rule name="Add js document.domain when no head" preCondition="isHTML" enabled="true" patternSyntax="ECMAScript" stopProcessing="true">
                    &lt;match filterByTags="None" pattern="&lt;html>[^&lt;]*&lt;body>" negate="false" />
                    &lt;conditions logicalGrouping="MatchAll" trackAllCaptures="true" />
                    &lt;action type="Rewrite" value="&lt;html>&lt;head>&lt;script type='text/javascript'>document.domain='DOMAIN_NAME';&lt;/script>&lt;/head>&lt;body>" />
                &lt;/rule>
                &lt;preConditions>
                    &lt;preCondition name="isHTML" logicalGrouping="MatchAny">
                        &lt;add input="{RESPONSE_CONTENT_TYPE}" pattern="^text/html" />
                    &lt;/preCondition>
                &lt;/preConditions>
            &lt;/outboundRules>				
        &lt;/rewrite>
    &lt;/system.webServer>
&lt;/configuration></pre>

And ProcessMaker web.config:
<pre>&lt;?xml version="1.0" encoding="UTF-8"?>
&lt;configuration>
    &lt;system.webServer>
        &lt;rewrite>
            &lt;rules>
                &lt;rule name="ProcessMaker Rule" stopProcessing="true">
                   &lt;match url="^.*/(.*)$" ignoreCase="true" />
                    &lt;action type="Rewrite" url="app.php" />
                &lt;/rule>
            &lt;/rules>
	&lt;outboundRules>
                &lt;rule name="add document.domain to script tags" preCondition="isHTML and referrer is not pm" enabled="true" patternSyntax="ECMAScript" stopProcessing="true">
                    &lt;match filterByTags="None" pattern="&lt;script" />
                    &lt;action type="Rewrite" value="&lt;script type='text/javascript'>document.domain='DOMAIN_NAME';&lt;/script>&lt;script" />
                &lt;/rule>
                &lt;preConditions>
                    &lt;preCondition name="isHTML and referrer is not pm">
                        &lt;add input="{RESPONSE_CONTENT_TYPE}" pattern="^text/html" />
                        &lt;add input="{HTTP_X_ORIGINAL_URL}" pattern="^/sys[^/]+/[^/]+/[^/]+/processes/" negate="true" />
                        &lt;add input="{HTTP_X_ORIGINAL_URL}" pattern="^/sys[^/]+/[^/]+/[^/]+/designer\?prj_uid=([0-9a-f]*)$" negate="true" />
                    &lt;/preCondition>
                &lt;/preConditions>
            &lt;/outboundRules>
        &lt;/rewrite>
    &lt;/system.webServer>
&lt;/configuration></pre>

[[Next post installations steps]]