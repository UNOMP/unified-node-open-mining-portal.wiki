
* `./profit.sh` will calculate the workers estimated earning based off of the balances they have mined in each coin and set an entry in the database for each. Run this file directly before * ./payment.sh to get the most current pricing/payout calulations.
* Ensure the wallets have sufficient coins to pay. To verify, run `‘cat ~/unomp/multipool/alerts/cronprofit.sh’` and look at the last part of the output. It will look similar to this:

> I need  0.00000048  BTC to pay (1Febv3qjJ2DrYu43SdbGWSvdguo9KDKQkC)<br>
> I need  51.10089857  XPY to pay (PDFyTkJtR6GQASxq6skTbRTPT8jpXasq6Z)<br>
> I need  40.8401649  CCN to pay (Cbgb22yXtzTCb4vTXF7WidzBLB5BLpvwVv)<br>

* `./payment.sh` will clear the workers balance and pay all of the workers from the coin daemon of your choice.