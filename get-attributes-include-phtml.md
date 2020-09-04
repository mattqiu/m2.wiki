 
 $id = $product->getData('entity_id');
 $_product = $block->getProductById($id);
 $attributes = $product->getAttributes();
 foreach ($attributes as $k => $attribute) { 
     echo $k;echo ' 9<br />';
     echo $attribute->getAttributeGroupId();
     //echo $attribute->getAttributeCode(); echo '1<br />';
     //echo $attribute->getStoreLabel(); echo '2<br />';
     //echo $attribute->getFrontendLabel(); echo '3<br />';
     //echo $attribute->getFrontend()->getLabel(); echo '4<br />';
     
     // you might not get value for all attributes
     //var_dump($attribute->getFrontend()->getValue($product)); echo '<br />';    
 }
 echo $attributes['cam_alarm_email']->getStoreLabel();
 echo $attributes['cam_alarm_email']->getFrontend()->getValue($product);
 //echo $attributes['cam_sensor']->getStoreLabel();
 exit;







    $objectManager = \Magento\Framework\App\ObjectManager::getInstance(); 
    $product_id = $product->getData('entity_id');
    $attributeSetId = 50;//your_attributeSetId
       $attributeSet = $objectManager->create('Magento\Eav\Api\AttributeSetRepositoryInterface');
       $attributeSetRepository = $attributeSet->get($attributeSetId);
       //$attribute_set_name = $attributeSetRepository->getAttributeSetName(); 
       $attributeGroupCollection = $objectManager->get ( 'Magento\Eav\Model\Entity\Attribute\Group' )->getCollection ();
       //$attributeGroupCollection->addFieldToFilter ( 'attribute_group_name', 'Camera Features'); 
       $attributeGroupCollection->addFieldToFilter ( 'attribute_set_id', $attributeSetId );
       $attributeGroupId = '';
       foreach ( $attributeGroupCollection as $attributeGroup ) {
           print_r(get_class_methods($attributeGroup));
        echo $attributeGroupId = $attributeGroup->getId ();
        echo $attributeGroupId = $attributeGroup->getAttributeGroupName ();
           //break;
       }
       $attributeCollection = $objectManager->get ( 'Magento\Eav\Model\Entity\Attribute' )->getCollection ();
       $attributeCollection->setAttributeSetFilter ( $attributeSetId );
       $attributeCollection->setAttributeGroupFilter ( $attributeGroupId );
   
       echo "<pre>";
       print_r($attributeCollection->getData());
   
    exit;

















exit;
 
 $product_id = $product->getData('entity_id');
 $attributeSetId = 50;//your_attributeSetId
    $attributeSet = $objectManager->create('Magento\Eav\Api\AttributeSetRepositoryInterface');
    $attributeSetRepository = $attributeSet->get($attributeSetId);
    //$attribute_set_name = $attributeSetRepository->getAttributeSetName(); 
    $attributeGroupCollection = $objectManager->get ( 'Magento\Eav\Model\Entity\Attribute\Group' )->getCollection ();
    $attributeGroupCollection->addFieldToFilter ( 'attribute_group_name', 'Camera Features'); 
    $attributeGroupCollection->addFieldToFilter ( 'attribute_set_id', $attributeSetId );
    $attributeGroupId = '';
    foreach ( $attributeGroupCollection as $attributeGroup ) {
        $attributeGroupId = $attributeGroup->getId ();
        break;
    }
    $attributeCollection = $objectManager->get ( 'Magento\Eav\Model\Entity\Attribute' )->getCollection ();
    $attributeCollection->setAttributeSetFilter ( $attributeSetId );
    $attributeCollection->setAttributeGroupFilter ( $attributeGroupId );

    echo "<pre>";
    print_r($attributeCollection->getData());
    foreach($attributeCollection->getData() as $v){
        
    }

 exit;
 echo $id = $product->getData('entity_id');var_dump($id);
 //$product = $block->getProductById($id); // load product bi ID
 $attributes = $product->getAttributes();
 foreach ($attributes as $key => $attribute) { 
    echo $key . '---' .$attribute->getAttributeCode() . '--' . $attribute->getStoreLabel() .'---'. $attribute->getFrontendLabel() . '---'. $attribute->getFrontend()->getLabel(); echo '<br />';
 
 // you might not get value for all attributes
    var_dump($attribute->getFrontend()->getValue($product)); echo '<br />';    
 }
var_dump($attributeSet->getList($a));

    exit;
        $id = $product->getData('entity_id');
        $_product = $block->getProductById($id);
        $attributes = $product->getAttributes();
        foreach ($attributes as $k => $attribute) { 
            echo $k;
            echo $attribute->getAttributeCode(); echo '<br />';
            echo $attribute->getStoreLabel(); echo '<br />';
            echo $attribute->getFrontendLabel(); echo '<br />';    
            echo $attribute->getFrontend()->getLabel(); echo '<br />';
            
            // you might not get value for all attributes
            //echo $attribute->getFrontend()->getValue($product); echo '<br />';    
        }





Lets say my custom file path is

app/design/frontend/{Package}/{theme}/Magento_Theme/templates/html/test.phtml

calling in xml layout file

<block class=”Magento\Framework\View\Element\Template” name=”test_file” template=”Magento_Theme::html/test.phtml”/>

Calling in blocks and cms pages

{{block class=”Magento\Framework\View\Element\Template” name=”test_file” template=”Magento_Theme::html/test.phtml”}}

Calling in any phtml file

<?php echo $this->getLayout()->createBlock(“Magento\Framework\View\Element\Template”)->setTemplate(“Magento_Theme::html/test.phtml”)->toHtml();?>

 



