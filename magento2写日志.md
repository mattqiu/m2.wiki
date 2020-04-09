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