Since version 18.05.xx, you can change the wifi country code in recalbox.conf to enable more wifi channels regarding your country.

Some channels are disabled in some countries:

|Channel|Frequency (Mhz)|North America|Japan|Most of World|
|:-:|:-:|:-:|:-:|:-:|
| 1 | 2412 | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| 2 | 2417 | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| 3 | 2422 | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| 4 | 2427 | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| 5 | 2432 | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| 6 | 2437 | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| 7 | 2442 | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| 8 | 2447 | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| 9 | 2452 | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| 10 | 2457 | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| 11 | 2462 | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| 12 | 2467 | :x: | :white_check_mark: | :white_check_mark: |
| 13 | 2472 | :x: | :white_check_mark: | :white_check_mark: |
| 14 | 2484 | :x: | :white_check_mark: (11b only) | :x: |

[Source](https://en.wikipedia.org/wiki/List_of_WLAN_channels)

Here is the parameter:
```
## Set Wifi region
wifi.region=US
```

|Country|Code|
|:-:|:-:|
|Austria|AT|
|Australia|AU|
|Belgium|BE|
|Brazil|BR|
|Canada|CA|
|Switzerland and Liechtenstein|CH|
|China|CN|
|Cyprus|CY|
|Czech Republic|CZ|
|Germany|DE|
|Denmark|DK|
|Estonia|EE|
|Spain|ES|
|Finland|FI|
|France|FR|
|United Kingdom|GB|
|Greece|GR|
|Hong Kong|HK|
|Hungary|HU|
|Indonesia|ID|
|Ireland|IE|
|Israel|IL|
|India|IN|
|Iceland|IS|
|Italy|IT|
|Japan|JP|
|Republic of Korea|KR|
|Lithuania|LT|
|Luxembourg|LU|
|Latvia|LV|
|Malaysia|MY|
|Netherlands|NL|
|Norway|NO|
|New Zealand|NZ|
|Philippines|PH|
|Poland|PL|
|Portugal|PT|
|Sweden|SE|
|Singapore|SG|
|Slovenia|SI|
|Slovak Republic|SK|
|Thailand|TH|
|Taiwan|TW|
|United States of America|US|
|South Africa|ZA|

More country codes [here](http://www.arubanetworks.com/techdocs/InstantWenger_Mobile/Advanced/Content/Instant%20User%20Guide%20-%20volumes/Country_Codes_List.htm#regulatory_domain_3737302751_1017918)