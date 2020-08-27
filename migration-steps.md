steps：
1,install data-migration-tool
    composer config repositories.magento composer https://repo.magento.com
    composer require magento/data-migration-tool:2.3.4

2,edit database config and crypt_key in in vendor/magento/data-migration-tool/etc/opensource-to-opensource/1.8.1.0/config.xml
    <source>
        <database host="localhost" name="m1" user="root" password="222222aaaaaa" />
    </source>
    <destination>
        <database host="localhost" name="magento2" user="root" password="222222aaaaaa"  />
    </destination>

     <crypt_key>ef593752d2a60390781a19b7ea49cbb1</crypt_key>

3,backup database
    
    backup:mysqldump -uroot -p  magento2 > magento2.2020.08.11.sql
    import in other database:source magento2.2020.08.11.sql

4,do migration
    sudo bin/magento migrate:settings -r vendor/magento/data-migration-tool/etc/opensource-to-opensource/1.8.1.0/config.xml
    sudo php -d memory_limit=-1 bin/magento migrate:data -r -a vendor/magento/data-migration-tool/etc/opensource-to-opensource/1.8.1.0/config.xml

    errors:
    1.SQLSTATE[08S01]: Communication link failure: 1153 Got a packet bigger than 'max_allowed_packet' bytes
        vi /etc/mysql/mysql.conf.d/mysqld.cnf add max_allowed_packet=1590M 

5,modify tables
    1,store_group
        1,
        SET FOREIGN_KEY_CHECKS = 0;
        delete from store_group where `group_id` > '1';
        SET FOREIGN_KEY_CHECKS = 1;

        2,
        SET FOREIGN_KEY_CHECKS = 0;
        UPDATE store_group SET name='Main Website Store',code='main_website_store' where `group_id` = '1';
        SET FOREIGN_KEY_CHECKS = 1;

    2,store
        1,
        SET FOREIGN_KEY_CHECKS = 0;
        delete from store where `store_id` > '2';
        SET FOREIGN_KEY_CHECKS = 1;

        2,
        SET FOREIGN_KEY_CHECKS = 0;
        UPDATE store SET sort_order='1' where `store_id` = '1';
        UPDATE store SET name='German',sort_order='0' where `store_id` = '2';
        SET FOREIGN_KEY_CHECKS = 1;

    3,store_website
        1,
        SET FOREIGN_KEY_CHECKS = 0;
        delete from store_website where `website_id` > '1';
        SET FOREIGN_KEY_CHECKS = 1;

        2,
        SET FOREIGN_KEY_CHECKS = 0;
        UPDATE store_website SET name='Main Website',code='base' where `website_id` = '1';
        SET FOREIGN_KEY_CHECKS = 1;

================================================
    4,sales_order
        SET FOREIGN_KEY_CHECKS = 0;
        UPDATE sales_order SET store_id='1' where `store_id` > '1';
        SET FOREIGN_KEY_CHECKS = 1;

    5,rating_option_vote_aggregated
        SET FOREIGN_KEY_CHECKS = 0;
        UPDATE rating_option_vote_aggregated SET store_id='1' where `store_id` > '1';
        SET FOREIGN_KEY_CHECKS = 1;

    6,./mergeCustomerOrders.sh
        SET FOREIGN_KEY_CHECKS = 0;
        UPDATE customer_entity SET website_id='1' where `website_id` > '1';
        UPDATE customer_entity SET store_id='1' where `store_id` > '1';
        SET FOREIGN_KEY_CHECKS = 1;

errors：
1，The website with id 2 that was requested wasn't found. Verify the website and try again.
    SET FOREIGN_KEY_CHECKS = 0;
    delete from core_config_data where scope='websites' and scope_id>='2';
    delete from core_config_data where scope='stores' and scope_id>='2';
    SET FOREIGN_KEY_CHECKS = 1;

2，no link store found
    SET FOREIGN_KEY_CHECKS = 0;
    UPDATE `inventory_stock_sales_channel` SET `code` = 'base' WHERE `type` = 'website' AND `code` = 'austria';
    delete from inventory_stock_sales_channel where code !='base';
    SET FOREIGN_KEY_CHECKS = 1;



3,user doesn't display in backend
    sudo bin/magento indexer:reindex

4,backend -> sales -> orders:The store that was requested wasn't found. Verify the store and try again.
    SET FOREIGN_KEY_CHECKS = 0;
    UPDATE `sales_bestsellers_aggregated_daily` SET `store_id` = 1 WHERE `store_id` > 1;
    UPDATE `sales_bestsellers_aggregated_monthly` SET `store_id` = 1 WHERE `store_id` > 1;
    UPDATE `sales_bestsellers_aggregated_yearly` SET `store_id` = 1 WHERE `store_id` > 1;
    UPDATE `sales_creditmemo` SET `store_id` = 1 WHERE `store_id` > 1;
    UPDATE `sales_creditmemo_grid` SET `store_id` = 1 WHERE `store_id` > 1;
    UPDATE `sales_invoice` SET `store_id` = 1 WHERE `store_id` > 1;
    UPDATE `sales_invoice_grid` SET `store_id` = 1 WHERE `store_id` > 1;
    UPDATE `sales_invoiced_aggregated` SET `store_id` = 1 WHERE `store_id` > 1;
    UPDATE `sales_invoiced_aggregated_order` SET `store_id` = 1 WHERE `store_id` > 1;
    UPDATE `sales_order_aggregated_created` SET `store_id` = 1 WHERE `store_id` > 1;
    UPDATE `sales_order_aggregated_updated` SET `store_id` = 1 WHERE `store_id` > 1;
    UPDATE `sales_order_grid` SET `store_id` = 1 WHERE `store_id` > 1;
    UPDATE `sales_order_item` SET `store_id` = 1 WHERE `store_id` > 1;
    UPDATE `sales_refunded_aggregated` SET `store_id` = 1 WHERE `store_id` > 1;
    UPDATE `sales_refunded_aggregated_order` SET `store_id` = 1 WHERE `store_id` > 1;
    UPDATE `sales_sequence_meta` SET `store_id` = 1 WHERE `store_id` > 1;
    UPDATE `sales_shipment` SET `store_id` = 1 WHERE `store_id` > 1;
    UPDATE `sales_shipment_grid` SET `store_id` = 1 WHERE `store_id` > 1;
    UPDATE `sales_shipping_aggregated` SET `store_id` = 1 WHERE `store_id` > 1;
    UPDATE `sales_shipping_aggregated_order` SET `store_id` = 1 WHERE `store_id` > 1;
    UPDATE `review_entity_summary` SET `store_id` = 1 WHERE `store_id` > 1;
    UPDATE `review_detail` SET `store_id` = 1 WHERE `store_id` > 1;
    SET FOREIGN_KEY_CHECKS = 1;

    after mergeProductReviews run:
    SET FOREIGN_KEY_CHECKS = 0;
    delete `review_store` WHERE `store_id` > 1;
    SET FOREIGN_KEY_CHECKS = 1;

    CREATE table review_store2 like review_store

https://github.com/magento/data-migration-tool/issues/406


product reviews
1.catalog_product_entity
example product id:763
INSERT INTO `catalog_product_entity` (`entity_id`, `entity_type_id`, `attribute_set_id`, `type_id`, `sku`, `created_at`, `updated_at`, `has_options`, `required_options`)
VALUES(763, 4, 26, 'simple', '4260226125796', '2014-03-11 09:23:05', '2020-07-01 08:21:05', 0, 0);

2.catalog_product_entity_varchar
INSERT INTO `catalog_product_entity_varchar` (`value_id`, `entity_type_id`, `attribute_id`, `store_id`, `entity_id`, `value`)
VALUES (32970, 4, 56, 0, 763, 'IN-5907HD WiFi silver');


3.find the attribute name in eav_attribute
attribute_id=56	 	attribute_code=name	 frontend_label=Name

INSERT INTO `review` (`review_id`, `created_at`, `entity_id`, `entity_pk_value`, `status_id`)
VALUES(2686, '2014-10-27 09:26:41', 1, 763, 1);

INSERT INTO `review_detail` (`detail_id`, `review_id`, `store_id`, `title`, `detail`, `nickname`, `customer_id`)
VALUES
	(2686, 2673, 10, 'Mens Supra Skytop Grey Black Purple Shoes 96605\r\n', ' \r\n锘縯hey melt away stay.\r\n\r\n\"Philip does a whole lot plus, sadly, for a lot of about the following, it is difficult to be able to develop a gift that will something such as the following. Not every within a financial position to accomplish this.\"\r\n\r\nDue to the fact Spaulding was already your outlined performer regarding CBC Popular music, he desires folks will assistance your pet inside Searchlight match.\r\n\r\nHis / her account webpage features a photography, new music tracks and the switch for you to solid your election. You possibly can simply political election daily.\r\n\r\nSpaulding influences Halifax vicinity regarding painters and has to increase the risk for top ten to move for. Right after a election inside top ten, a victor moves on for the nation\'s voting. At present, there is no way to have a clue how Spaulding is doing within the vote depend.\r\n\r\n\"April Six is definitely the very last day of voting that i\'m trying to find most of the service Allow me to find.Inches\r\n\r\nBeyond the $20,500 amount of Yamaha new music products, Spaulding may even acquire a skilled taking of her original music \"We hold out.\" He was quoted saying kit will probably be donated to MacKenzie, which will sequentially give money the device to your melt away camp.閿樼笀usician with Rest of the world Coast plant\'s roots gains all the perks two business honours\r\n\r\nAny littlest regarding Twelve kids blessed for you to Jordan in addition to John Brake pedal for St. Fintan\'s, a residential area over the province\'s West Seacoast, he soon started actively playing electric guitar with the ages of seven just after observing their friends conduct along with moms and dads.\r\n\r\nMister. Brake came to Funeral service University for a long time after which calmed down inside Citadel McMurray, Alta., with his girlfriend and children. During his down time, he gamed performances during community bars and charitable organisation incidents, as well as jamming together with relatives and buddies.\r\n\r\nThe guy located being successful regarding regional and also nationalized radio station   like Independent Music Sales channel, which in turn highlights musicians who aren\'t authorized with a large report address a major labeled.\r\n\r\nAt the begining of The new year, Mr. Braking system ended up being nominated for two main Independent New music Sales channel Prizes: Greatest Men United states Specialist and Saving for any track \"Hot Lilac Woman.\"\r\n\r\nAfterwards which the summer season, he / she released your home entitled record, which had been made totally associated with audio Mr. Braking system has written. Which generated quite a few Indie Songs Sales channel Funds absolutely no\r\n \r\n \r\n \r\n<a href=http://appleconsulting.net/macsense/Images/supra.php?supra-tk-society-brown-white-p-483.html>http://appleconsulting.net/macsense/Images/supra.php?supra-tk-society-brown-white-p-483.html</a>\r\n<a href=http://appleconsulting.net/macsense/Images/supra.php?supra-chad-muska-skytop-blue-perf-p-284.html>http://appleconsulting.net/macsense/Images/supra.php?supra-chad-muska-skytop-blue-perf-p-284.html</a>\r\n<a href=http://apcontractors.com/css/supra.php?womens-supra-tk-society-beige-black-skate-shoes-44281-supra-1120.html?zenid=eab1b70928efe4e44e13a359581789f9>http://apcontractors.com/css/supra.php?womens-supra-tk-society-beige-black-skate-shoes-44281-supra-1120.html?zenid=eab1b70928efe4e44e13a359581789f9</a>\r\n<a href=http://apcontractors.com/css/supra.php?supra-skytop-high-tops-blackwhite-womens-43279-supra-881.html?zenid=eab1b70928efe4e44e13a359581789f9>http://apcontractors.com/css/supra.php?supra-skytop-high-tops-blackwhite-womens-43279-supra-881.html?zenid=eab1b70928efe4e44e13a359581789f9</a>\r\n<a href=http://appleconsulting.net/macsense/Images/supra.php?supra-vaider-yellowyellow-patent-p-484.html>http://appleconsulting.net/macsense/Images/supra.php?supra-vaider-yellowyellow-patent-p-484.html</a>\r\n', 'carpinteyrosna', NULL);



<?php
/**
 * php ./migration-plan/scripts/mergeProductReviews.php
 */
$map = [

];

$db = new PDO('mysql:host=localhost;dbname=m1', 'root', '222222aaaaaa');

try {
	/**
	 * 1.get old product id and put in file
	 */
	$producty_arr = [];
	foreach ($db->query('select entity_id,sku from catalog_product_entity') as $k => $row){

		print_r($row);
		//attribute_id=56 is product name
		foreach ($db->query('select value from catalog_product_entity_varchar where attribute_id=56 and store_id=0 and entity_id=' . $row['entity_id']) as $k2 => $row2){

			print_r($row2);
			$producty_arr[] = ['product_id' => $row['entity_id'], 'product_name' => $row2['value'], 'sku' => $row['sku']];
		}

    }
	$text = '<?php $product_arr = '.var_export($producty_arr, true).';'; 
	file_put_contents('./migration-plan/product_id_name.php', $text , FILE_APPEND | LOCK_EX);
	//`review_status` (1, 'Approved'),(2, 'Pending'),(3, 'Not Approved');
    /**foreach ($db->query('select distinct(review_id),entity_pk_value from review where status_id=1') as $row){

    	print_r($row);

    }**/

    $db = null; //关闭数据库

} catch (PDOException $e) {

    echo $e->getMessage();

}


<?php
/**
 * php ./migration-plan/scripts/mergeProductReviews.php
 */
$m1_product_arr = array (
	array (
	  'product_id' => '1614',
	  'product_name' => 'IN-8015 Full HD WiFi white',
	  'sku' => '4260226129084',
	),
	array (
	  'product_id' => '1615',
	  'product_name' => 'IN-8015 Full HD WiFi black',
	  'sku' => '4260226129077',
	),
	array (
	  'product_id' => '763',
	  'product_name' => 'IN-5907HD WiFi silver',
	  'sku' => '4260226125796',
	),
	array (
	  'product_id' => '1616',
	  'product_name' => 'IN-9008 Full HD WiFi white',
	  'sku' => '4260226129107',
	),
	array (
	  'product_id' => '1617',
	  'product_name' => 'IN-9008 Full HD WiFi black',
	  'sku' => '4260226129091',
	),
	array (
	  'product_id' => '1629',
	  'product_name' => 'IN-9008 Full HD PoE white',
	  'sku' => '4260226129251',
	),
	array (
	  'product_id' => '1630',
	  'product_name' => 'IN-9008 Full HD PoE black',
	  'sku' => '4260226129244',
	),
	array (
	  'product_id' => '1717',
	  'product_name' => 'IN-9010 Full HD WiFi white',
	  'sku' => '4260591890138',
	),
	array (
	  'product_id' => '1716',
	  'product_name' => 'IN-9010 Full HD WiFi black',
	  'sku' => '4260591890121',
	),
	array (
	  'product_id' => '1518',
	  'product_name' => 'PoE Splitter 12V ',
	  'sku' => '4260226126694',
	),
	array (
	  'product_id' => '1713',
	  'product_name' => 'IN-9020 Full HD WiFi white',
	  'sku' => '4260226129312',
	),
	array (
	  'product_id' => '1714',
	  'product_name' => 'IN-9020 Full HD WiFi black',
	  'sku' => '4260226129305',
	),
	array (
	  'product_id' => '1455',
	  'product_name' => 'IN-6001HD WiFi black',
	  'sku' => '4260226126533',
	),
	array (
	  'product_id' => '1519',
	  'product_name' => 'PoE Splitter 5V ',
	  'sku' => '4260226126687',
	),
	array (
	  'product_id' => '1529',
	  'product_name' => 'IN-6014HD WiFi white',
	  'sku' => '4260226126717',
	),
	array (
	  'product_id' => '1530',
	  'product_name' => 'IN-6014HD WiFi black',
	  'sku' => '4260226126700',
	),
	array (
	  'product_id' => '1724',
	  'product_name' => 'IN-8001 Full HD WiFi white',
	  'sku' => '4260591890176',
	),
	array (
	  'product_id' => '1715',
	  'product_name' => 'IN-8003 Full HD PoE white',
	  'sku' => '4260591890114',
	),
	array (
	  'product_id' => '1634',
	  'product_name' => 'IN-8015 Full HD PoE white',
	  'sku' => '4260226129282',
	),
	array (
	  'product_id' => '1635',
	  'product_name' => 'IN-8015 Full HD PoE black',
	  'sku' => '4260226129275',
	),
  
  );

$db = new PDO('mysql:host=localhost;dbname=magento2', 'root', '222222aaaaaa');

try {
	/**
	 * 1.get old product id and put in file
	 */
	$producty_arr = [];
	foreach ($m1_product_arr as $k => $row){
		//1.get new product_id by sku in magento2 database
		foreach ($db->query('select entity_id from catalog_product_entity where sku=' . $row['sku']) as $row2){
			$m1_product_arr[$k]['new_product_id'] = $row2['entity_id'];
			//print_r($m1_product_arr);
	
		}
    }

	foreach ($m1_product_arr as $k3 => $row3){
		//2.get approved reviews by product_id => entity_pk_value
		foreach ($db->query('select review_id,entity_pk_value from review where entity_pk_value=' . $row3['product_id'] . ' and status_id=1') as $row4){

			echo "update review set entity_pk_value={$row3['new_product_id']} where entity_pk_value={$row3['product_id']}\r\n";
			echo "update review_entity_summary set entity_pk_value={$row3['new_product_id']} where entity_pk_value={$row3['product_id']}\r\n";
			echo "update review_store set store_id=1 where store_id=0 \r\n";
			echo "delete from review_store  where store_id>1 \r\n\r\n\r\n";

			$db->query("update review set entity_pk_value={$row3['new_product_id']} where entity_pk_value={$row3['product_id']}");
			$db->query("update review_entity_summary set entity_pk_value={$row3['new_product_id']} where entity_pk_value={$row3['product_id']}");
			$db->query("update review_store set store_id=1 where store_id=0");
			//$db->query("delete from review_store  where store_id>1");
		}
	}
  	//`review_status` (1, 'Approved'),(2, 'Pending'),(3, 'Not Approved');
    /**foreach ($db->query('select distinct(review_id),entity_pk_value from review where status_id=1') as $row){

    	print_r($row);

    }**/

    $db = null; //关闭数据库

} catch (PDOException $e) {
    echo $e->getMessage();
}




