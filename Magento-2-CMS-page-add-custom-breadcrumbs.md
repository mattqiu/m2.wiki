Step 1: Firstly, you need to create a layout in your theme folder.

app/design/frontend/Vendor/Theme/Magento_Cms/layout/cms_page_view_selectable_<identifier>_<layoutname>.xml
/Users/instar/1.Work/m2/app/design/frontend/TemplateMonster/theme048/Magento_Cms/layout/cms_page_view_selectable_download-7011hd_7011hd.xml

Say for an example:

app/design/frontend/Vendor/Theme/Magento_Cms/layout/cms_page_view_selectable_about-us_custom.xml

Inside the  file enter CSS or JS or any custom code as shown below:

<page xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" layout="1column" xsi:noNamespaceSchemaLocation="urn:magento:framework:View/Layout/etc/page_configuration.xsd">
    <head>
        <css src="Vendor_Extension/css/aboutus.css"/>
    </head>
</page>
 
<page xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" layout="1column" xsi:noNamespaceSchemaLocation="urn:magento:framework:View/Layout/etc/page_configuration.xsd">
    <head>
        <css src="Vendor_Extension/css/aboutus.css"/>
    </head>
</page>
Step 2: Now, fire Caching Command

php bin/magento cache:flush
1
php bin/magento cache:flush
Step 3: Select the custom layout update from the backend.

From the Admin sidebar, browse Content > Settings > Pages
Select a specific CMS page and open it in edit mode.
Expand the Design tab, in the Custom Layout Update field choose the layout update you want to apply to the page.
Hit the Save button.








<?xml version="1.0"?>
<!--
/**
 * Copyright © 2015 Magento. All rights reserved.
 * See COPYING.txt for license details.
 */
-->
<page xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:View/Layout/etc/page_configuration.xsd">
    <body>
        <referenceContainer name="page.wrapper">
         </referenceContainer>

        <referenceContainer name="page.wrapper">
             <referenceBlock name="page.main.title" remove="true"/>
    <referenceBlock name="breadcrumbs" remove="true"/>
    <referenceContainer name="page.top">
        <block class="Magento\Theme\Block\Html\Breadcrumbs" name="breadcrumbs.cms">
            <action method="addCrumb">
                <argument name="crumbName" xsi:type="string">home</argument>
                <argument name="crumbInfo" xsi:type="array">
                    <item name="title" xsi:type="string">Home</item>
                    <item name="label" xsi:type="string">Home</item>
                    <item name="link" xsi:type="string">/</item>
                </argument>
            </action> 
            <action method="addCrumb">
                <argument name="crumbName" xsi:type="string">Download</argument>
                <argument name="crumbInfo" xsi:type="array">
                    <item name="title" xsi:type="string">Download</item>
                    <item name="label" xsi:type="string">Download</item>
                    <item name="link" xsi:type="string">/download-center</item>
                </argument>
            </action>
            <action method="addCrumb">
                <argument name="crumbName" xsi:type="string"></argument>
                <argument name="crumbInfo" xsi:type="array">
                    <item name="title" xsi:type="string">Outdoor cameras</item> 
                    <item name="label" xsi:type="string">Outdoor cameras</item> 
                </argument>
            </action>
            <action method="addCrumb">
                <argument name="crumbName" xsi:type="string">IN-7011HD</argument>
                <argument name="crumbInfo" xsi:type="array">
                    <item name="title" xsi:type="string">IN-7011HD</item> 
                    <item name="label" xsi:type="string">IN-7011HD</item> 
                </argument>
            </action>
        </block>
    </referenceContainer>
</referenceContainer>
    </body>
</page>
