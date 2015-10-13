**This section gives mandatory configuration steps to be able to use ProcessMaker with GLPI via the plugin.**

1. Configure outbound rewrite rules to GLPI web site and ProcessMaker web site.  

You need to add outbound rewrite rule in order to permit execution of some Cross Reference Javascript calls when running ProcessMaker inside an iFrame from a ticket. You'll have to replace the DOMAIN_NAME by your own domain. See GLPI web.config:
<pre>&lt;outboundRules>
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
                &lt;customTags>
               &lt;/customTags>
&lt;/outboundRules></pre>

And ProcessMaker web.config:
<pre>&lt;outboundRules>
                &lt;rule name="add document.domain to script tags" preCondition="isHTML and referrer is not pm" enabled="true" patternSyntax="ECMAScript" stopProcessing="true">
                    &lt;match filterByTags="None" pattern="&lt;script" />
                    &lt;action type="Rewrite" value="&lt;script type='text/javascript'>document.domain='DOMAIN_NAME';&lt;/script>&lt;script" />
                    &lt;conditions>
                    &lt;/conditions>
                &lt;/rule>
                &lt;preConditions>
                    &lt;preCondition name="isHTML and referrer is not pm">
                        &lt;add input="{RESPONSE_CONTENT_TYPE}" pattern="^text/html" />
                        &lt;add input="{HTTP_X_ORIGINAL_URL}" pattern="^/sys[^/]+/[^/]+/[^/]+/processes/" negate="true" />
                        &lt;add input="{HTTP_X_ORIGINAL_URL}" pattern="^/sys[^/]+/[^/]+/[^/]+/designer\?prj_uid=([0-9a-f]*)$" negate="true" />
                    &lt;/preCondition>
                &lt;/preConditions>
            &lt;/outboundRules></pre>
