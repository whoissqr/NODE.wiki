I need a page to display some 'static' data from postgresql database in d3 chart; I need to implement a nested query here - <br>
step 1, I need to get a list of distinct tester names from database; <br>
step 2, Then for each tester name, I want to retrieve its last record in a huge table. <br>

Analysis:<br>
a) step 1 is a prerequisite of step 2; therefore, step 2 queries need to be nested inside the call back of step 1 query. <br>
b) And, the multiple queries for each tester in step 2 should be run in parallel to each other and how fast it can should be limited by database server capability; our http server shouldn't wait for each to complete and proceed with the next; here, the asynchronous feature of nodejs comes into the scene nicely. We can just make use of the **async.each(…) **api to implement this. <br>
c) We can simply declare an array (lastE10stateArray) to hold the step 2 query result. For each query, it just pushes its processed database results to the array. 
  

    //use this to hold all queries results
    `var lastE10stateArray = new Array();`
    //this query will be called for each tester id inside the callback
    `var getLastE10Status = function(testerid, cb) { // called once for each project row	    
				query('SELECT * FROM e10state WHERE testerid=\''+testerid+'\' ORDER BY startdt DESC LIMIT 1', 
					function(err, rows, result) {
					if(err) return cb(err); // let Async know there was an error. Further processing will stop
					var lastE10state = {};
					var startdt = new Date(rows[0].startdt);
					var now = new Date();
					var timeDiff = (now - startdt)/1000;   //in sec
					timeDiff = Math.round(timeDiff/3600);  //in hours
					lastE10state["startdt"] = startdt.toISOString().slice(0,10).replace(/-/g,"");
					lastE10state["testername"] = testerid;
					lastE10state["hours_elapsed"] = timeDiff;
					lastE10state["category"] = rows[0].category;
					lastE10state["username"] = rows[0].username;
					lastE10state["reason1"] = rows[0].reason1;
					lastE10state["reason2"] = rows[0].reason2;
					lastE10stateArray.push(lastE10state);
					cb(null); // no error, continue with next projectRow, if any
				});
    };`

    //step 1 query and its callback
    `router.get('/KKKK, function(req, res) {
		query.connectionParameters = 'postgres://name:pwd@172.22.22.22/someDB';      
		var testers = new Array();	
		query('SELECT DISTINCT \"testerid\" AS tester from lotintro', function(err, rows, result) {
			assert.equal(rows, result.rows);
			for (var i = 0; i < rows.length; i++) {
				var testerName = rows[i].tester;
				if(testerName.match('KYEC*')) {
					if(testerName.search('XAP')!=-1) continue;  //filter out names like KYECXAP**; those are testing data;
										testers.push(testerName);
				}
			}
			lastE10stateArray = new Array(); //to clear array upon page refresh
			async.each(testers, getLastE10Status, function(err) {
				if (err) return console.error(err);	   

				var lastE10state_93k = new Array();
				var lastE10state_t2k = new Array();
				for (var i = 0; i < lastE10stateArray.length; i++) {
					var testerName = lastE10stateArray[i].testername;
					if(testerName.search('93K')!=-1){
                                lastE10state_93k.push(lastE10stateArray[i]);
					}else{	
	
                                lastE10state_t2k.push(lastE10stateArray[i]);
					}
				}       		        		        
				res.render('dal', {t2ktesters:lastE10state_t2k, v93ktesters:lastE10state_93k});	
			});
		});
    });`