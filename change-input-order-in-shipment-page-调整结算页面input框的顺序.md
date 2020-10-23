所有字段定义在/Users/instar/1.Work/m2/vendor/magento/module-customer/etc/di.xml
<item name="customer_address" xsi:type="array">
                    <item name="city" xsi:type="string">customer_address</item>
                    <item name="company" xsi:type="string">customer_address</item>
                    <item name="country_id" xsi:type="string">customer_address</item>
                    <item name="fax" xsi:type="string">customer_address</item>
                    <item name="firstname" xsi:type="string">customer_address</item>
                    <item name="lastname" xsi:type="string">customer_address</item>
                    <item name="middlename" xsi:type="string">customer_address</item>
                    <item name="postcode" xsi:type="string">customer_address</item>
                    <item name="prefix" xsi:type="string">customer_address</item>
                    <item name="region" xsi:type="string">customer_address</item>
                    <item name="region_id" xsi:type="string">customer_address</item>
                    <item name="street" xsi:type="string">customer_address</item>
                    <item name="suffix" xsi:type="string">customer_address</item>
                    <item name="telephone" xsi:type="string">customer_address</item>
                    <item name="vat_id" xsi:type="string">customer_address</item>
                    <item name="vat_is_valid" xsi:type="string">customer_address</item>
                    <item name="vat_request_date" xsi:type="string">customer_address</item>
                    <item name="vat_request_id" xsi:type="string">customer_address</item>
                    <item name="vat_request_success" xsi:type="string">customer_address</item>
                </item>

/Users/instar/1.Work/m2/app/design/frontend/TemplateMonster/theme048/Magento_Checkout/layout/checkout_index_index.xml

<referenceBlock name="checkout.root">
            <arguments>
                <argument name="jsLayout" xsi:type="array">
                    <item name="components" xsi:type="array">
                        <item name="checkout" xsi:type="array">
                            <item name="children" xsi:type="array">
                                <item name="steps" xsi:type="array">
                                    <item name="children" xsi:type="array">
                                        <item name="shipping-step" xsi:type="array">
                                            <item name="children" xsi:type="array">
                                                <item name="shippingAddress" xsi:type="array">

                                                    <item name="children" xsi:type="array">
                                                        <item name="shipping-address-fieldset" xsi:type="array">
                                                            <item name="children" xsi:type="array">
                                                                <item name="street" xsi:type="array">
                                                                    <item name="sortOrder" xsi:type="string">4</item>
                                                                </item>
                                                                <item name="postcode" xsi:type="array">
                                                                    <item name="sortOrder" xsi:type="string">5</item>
                                                                </item>
                                                                <item name="city" xsi:type="array">
                                                                    <item name="sortOrder" xsi:type="string">6</item>
                                                                </item>
                                                                <item name="region_id" xsi:type="array">
                                                                    <item name="sortOrder" xsi:type="string">8</item>
                                                                </item>
                                                                <item name="country_id" xsi:type="array">
                                                                    <item name="sortOrder" xsi:type="string">7</item>
                                                                </item>
                                                                <item name="lastname" xsi:type="array">
                                                                    <item name="sortOrder" xsi:type="string">2</item>
                                                                </item>
                                                                <item name="firstname" xsi:type="array">
                                                                    <item name="sortOrder" xsi:type="string">1</item>
                                                                </item>
                                                                <item name="company" xsi:type="array">
                                                                    <item name="sortOrder" xsi:type="string">3</item>
                                                                </item>
                                                                <item name="telephone" xsi:type="array">
                                                                    <item name="sortOrder" xsi:type="string">119</item>
                                                                </item>
                                                            </item>
                                                        </item>
                                                    </item>
                                                </item>
                                            </item>
                                        </item>
                                    </item>
                                </item>
                            </item>
                        </item>
                    </item>
                </argument>
            </arguments>
        </referenceBlock>