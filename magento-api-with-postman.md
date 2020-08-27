set variables. In our case they are:
 magento_api_url: https://magentourl/index.php/rest
 admin_username: your admin username
 admin_password: your admin password
https://amasty.com/blog/how-to-test-magento-2-api-with-postman-part-1/

1,post  {{magento_api_url}}/all/V1/integration/admin/token?username={{admin_username}}&password={{admin_password}}
Query Params:
username：{{admin_username}}
password：{{admin_password}}
result:"0w61i2qrq8xwrsivl2f6kun4yppkivb7"







