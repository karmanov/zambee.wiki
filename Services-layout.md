# Services layout
## Port Mapping
The port schema follows the following rules:

|            	| protocol 	| application id 	| instance counter 	|
|------------	|----------	|----------------	|------------------	|
| http       	| 1        	| 0-99           	| 0-99             	|
| jmx        	| 2        	| 0-99           	| 0-99             	|
| debug      	| 3        	| 0-99           	| 0-99             	|
| management 	| 4        	| 0-99           	| 0-99             	|

| appName              	| http port 	| jmx port 	| debug port 	| management port 	| DB 	|
|----------------------	|-----------	|----------	|------------	|-----------------	|----	|
| config-service       	| 10000     	| 20000    	| 30000      	| 40000           	| -- 	|
| api-gatekeeper       	| 10100     	| 20100    	| 30100      	| 40100           	| -- 	|
| crawler-service      	| 10200     	| 20200    	| 30200      	| 40200           	| -- 	|
| bookmarks-service    	| 10300     	| 20300    	| 30300      	| 40300           	| -- 	|
| news-fetcher-service 	| 10400     	| 20400    	| 30400      	| 40400           	| -- 	|
| eureka-service       	| 10500     	| 20500    	| 30500      	| 40500           	| -- 	|