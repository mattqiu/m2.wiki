SELECT * FROM `magento2`.`eav_attribute` WHERE CAST(`magento2`.`eav_attribute`.`attribute_code` AS CHAR CHARACTER SET utf8) COLLATE utf8_general_ci LIKE '%links_exist%' OR CAST(`magento2`.`eav_attribute`.`attribute_model` AS CHAR CHARACTER SET utf8) COLLATE utf8_general_ci LIKE '%links_exist%' OR CAST(`magento2`.`eav_attribute`.`backend_model` AS CHAR CHARACTER SET utf8) COLLATE utf8_general_ci LIKE '%links_exist%' OR CAST(`magento2`.`eav_attribute`.`backend_type` AS CHAR CHARACTER SET utf8) COLLATE utf8_general_ci LIKE '%links_exist%' OR CAST(`magento2`.`eav_attribute`.`backend_table` AS CHAR CHARACTER SET utf8) COLLATE utf8_general_ci LIKE '%links_exist%' OR CAST(`magento2`.`eav_attribute`.`frontend_model` AS CHAR CHARACTER SET utf8) COLLATE utf8_general_ci LIKE '%links_exist%' OR CAST(`magento2`.`eav_attribute`.`frontend_input` AS CHAR CHARACTER SET utf8) COLLATE utf8_general_ci LIKE '%links_exist%' OR CAST(`magento2`.`eav_attribute`.`frontend_label` AS CHAR CHARACTER SET utf8) COLLATE utf8_general_ci LIKE '%links_exist%' OR CAST(`magento2`.`eav_attribute`.`frontend_class` AS CHAR CHARACTER SET utf8) COLLATE utf8_general_ci LIKE '%links_exist%' OR CAST(`magento2`.`eav_attribute`.`source_model` AS CHAR CHARACTER SET utf8) COLLATE utf8_general_ci LIKE '%links_exist%' OR CAST(`magento2`.`eav_attribute`.`default_value` AS CHAR CHARACTER SET utf8) COLLATE utf8_general_ci LIKE '%links_exist%' OR CAST(`magento2`.`eav_attribute`.`note` AS CHAR CHARACTER SET utf8) COLLATE utf8_general_ci LIKE '%links_exist%'

全局找attribute_code为links_exist的attribute_id

UPDATE catalog_product_entity_int SET value=null WHERE attribute_id="127" AND entity_id="57";

bin/magento indexer:reindex


clean cache
