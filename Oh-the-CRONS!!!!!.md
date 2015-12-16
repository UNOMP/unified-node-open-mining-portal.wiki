Make your crontab file look similar to this:<br>

    PATH="/bin:/usr/bin:/sbin:/usr/sbin:/usr/local/bin"
    3 6 * * *  ~/unomp/multipool/payment.sh > ~/unomp/multipool/alerts/payout.log 2>&1
    2,7,12,17,22,27,32,37,42,47,52,57 * * * *  ~/unomp/multipool/profit.sh > ~/unomp/multipool/alerts/cronprofit.log 2>&1
    0 */2 * * *  ~/unomp/multipool/exchange.sh<br>
    */30 * * * *  ~/unomp/multipool/price.sh<br>
    */5 * * * *  ~/unomp/multipool/hashrate.sh<br>
    1,6,11,16,21,26,31,36,41,46,51,56 * * * *   ~/unomp/multipool/average.sh<br>
    */5 * * * *  ~/home/sigwo/unomp/multipool/proxy.sh<br>
    */5 * * * *  cp /home/sigwo/unomp/sha256.txt ~/unomp/website/static/<br>
    */5 * * * *  cp /home/sigwo/unomp/scrypt.txt ~/unomp/website/static/<br>
    */5 * * * *  cp /home/sigwo/unomp/x11.txt ~/unomp/website/static/<br>

    # Redis<br>
    # Do BGSAVE<br>
    # 20  15 * * *    redis-cli bgsave<br>

    # ... or call more complex script (example is commented)<br>
    35 15 * * *     ~/unomp/multipool/backups/redis-backup.sh<br>

This will make the backend run like clockwork :)