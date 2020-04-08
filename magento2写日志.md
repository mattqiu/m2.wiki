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

