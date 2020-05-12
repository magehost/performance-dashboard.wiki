## Dev Environment
```
cd ~/magento2
composer config repositories.mh_performance_dashboard vcs git@github.com:magehost/performance-dashboard.git
composer require --prefer-source  magehost/performance-dashboard:dev-master
php bin/magento module:enable MageHost_PerformanceDashboard
php bin/magento setup:upgrade
php bin/magento setup:di:compile
php bin/magento setup:static-content:deploy
```

## Before Release
```
cd ~/magento2
test -d magento-coding-standard || composer create-project magento/magento-coding-standard --stability=dev magento-coding-standard
composer --working-dir=magento-coding-standard update
{
    magento-coding-standard/vendor/bin/phpcbf  --standard=Magento2  vendor/magehost/performance-dashboard
    clear
    magento-coding-standard/vendor/bin/phpcs  --standard=Magento2  vendor/magehost/performance-dashboard
    printf "\e[31m%s\e[0m\n" "$( magento-coding-standard/vendor/bin/phpcs  --standard=Magento2  app/code/MageHost/PerformanceDashboard  --severity=10)"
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
* Test zip file using [validate_m2_package.php](https://raw.githubusercontent.com/magento/marketplace-tools/master/validate_m2_package.php)

## Upload to Marketplace
* Using [Edit Extension](https://developer.magento.com/extension/version/edit/id/22738/)
* In release notes paste changes since [current version in Marketplace](https://marketplace.magento.com/magehost-performance-dashboard.html)