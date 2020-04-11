Welcome to the m2 wiki!

写日志
protected function log($msg) {
        if (is_array($msg) || is_object($msg)) {
            $msg = print_r($msg, true);
        }
        $_objectManager = \Magento\Framework\App\ObjectManager::getInstance();
        $msg = '['.date('Y-m-d H:i:s').']: '.$msg.__LINE__.__FILE__."\n";
        $directory = $_objectManager->get('\Magento\Framework\Filesystem\DirectoryList');
        file_put_contents($directory->getPath('log').'/mattqiu.log', $msg, FILE_APPEND);
    }

忘记管理员密码
bin/magento admin:user:create

sudo bin/magento catalog:image:resize报错：
libpng warning: Interlace handling should be turned on when using png_read_image
先执行find . -iname '*.png' -execdir convert {} -interlace none {} \;，然后再resize

商品详情页slider不显示大图
sudo vi vendor/magento/module-catalog/Block/Product//View/Gallery.php 
foreach ($this->getGalleryImagesConfig()->getItems() as $imageConfig) {
                $object_key = ($imageConfig->getData('data_object_key') == 'medium_image_url') ? 'large_image_url' : $imageConfig->getData('data_object_key');

                $imageItem->setData(
                        $imageConfig->getData('json_object_key'),
                        $image->getData($object_key)
                        //$image->getData($imageConfig->getData('data_object_key'))
                );
            }
            $imagesItems[] = $imageItem->toArray();

convert: /lib64/libjpeg.so.62: version `LIBJPEG_6.2' not found (required by /usr/lib64/libtiff.so.5)
yum install libpng libpng-devel libtiff libtiff-devel libjpeg-turbo libjpeg-turbo-devel
