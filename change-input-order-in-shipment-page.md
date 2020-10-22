SELECT * FROM `eav_attribute` WHERE `attribute_code` LIKE '% postcode%';

INSERT INTO `m2`.`eav_attribute`(`attribute_id`, `entity_type_id`, `attribute_code`) VALUES (28, 2, 'postcode');
INSERT INTO `m2`.`eav_attribute`(`attribute_id`, `entity_type_id`, `attribute_code`) VALUES (223, 12, 'postcode');

INSERT INTO `m2`.`eav_entity_type`(`entity_type_id`, `entity_type_code`, `entity_model`) VALUES (2, 'customer_address', 'Magento\\Customer\\Model\\ResourceModel\\Address', 'Magento\\Customer\\Model\\Attribute', 'customer_address_entity');
INSERT INTO `m2`.`eav_entity_type`(`entity_type_id`, `entity_type_code`, `entity_model`, `attribute_model`, `entity_table`) VALUES (12, 'order_address', 'Magento\\Sales\\Model\\Order\\Address');

INSERT INTO `m2`.`customer_eav_attribute`(`attribute_id`, `is_visible`, `input_filter`, `multiline_count`, `validate_rules`, `is_system`, `sort_order`, `data_model`, `is_used_in_grid`, `is_visible_in_grid`, `is_filterable_in_grid`, `is_searchable_in_grid`) VALUES (28, 1, NULL, 0, '[]', 1, 110, 'Magento\\Customer\\Model\\Attribute\\Data\\Postcode', 1, 1, 1, 1);