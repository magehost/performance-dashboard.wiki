## Dev Environment
```
cd ~/magento2
mkdir -p app/code/MageHost
git clone https://github.com/magehost/performance-dashboard app/code/MageHost/PerformanceDashboard
php bin/magento module:enable MageHost_PerformanceDashboard
php bin/magento setup:upgrade
php bin/magento setup:di:compile
php bin/magento setup:static-content:deploy
```

## Before Release
```
test -d magento-coding-standard || composer create-project --repository=https://repo.magento.com magento/marketplace-eqp magento-coding-standard
#composer config repositories.magento_marketplace-eqp vcs https://github.com/magento/marketplace-eqp
#composer require --dev  squizlabs/php_codesniffer:2.6.2  magento/marketplace-eqp:1.0.5
composer --working-dir=magento-coding-standard update
#vendor/bin/phpcs --config-set installed_paths "$(pwd)/magento-coding-standard"
{
    magento-coding-standard/vendor/bin/phpcbf  app/code/MageHost/PerformanceDashboard  --standard=MEQP2
    clear
    magento-coding-standard/vendor/bin/phpcs   app/code/MageHost/PerformanceDashboard  --standard=MEQP2
    printf "\e[31m%s\e[0m\n" "$( magento-coding-standard/vendor/bin/phpcs   app/code/MageHost/PerformanceDashboard  --standard=MEQP2 --severity=10)"
}
```
* Update [composer.json](https://github.com/magehost/performance-dashboard/blob/master/composer.json)
* Update [screenshot](https://github.com/magehost/performance-dashboard/blob/master/doc/screenshot.png)
* Update [README.md](https://github.com/magehost/performance-dashboard/blob/master/README.md)
* Update [CHANGELOG.md](https://github.com/magehost/performance-dashboard/blob/master/CHANGELOG.md)
* Update [Install Guide](https://docs.google.com/document/d/1wN75IXYpYvBBMdMdVLDbbsNS5itp1SdNB0Eysf1zj2M/)
* Update [User Guide](https://docs.google.com/document/d/1gLJVMtEORojexTtku7hn1PGVE1RRkGT2s6PoSZwYdZA/) - includes screenshot

## Draft and Test Release
* Create [GitHub Release](https://github.com/magehost/performance-dashboard/releases/new)
* Download file, must be named `performance-dashboard-1.##.0.zip`
* Test zip file using [validate_m2_package.php](https://github.com/magento/marketplace-tools/blob/master/validate_m2_package.php)

## Upload to Marketplace
* Using [Edit Extension](https://developer.magento.com/extension/version/edit/id/22738/)
* In release notes paste changes since [current version in Marketplace](https://marketplace.magento.com/magehost-performance-dashboard.html)