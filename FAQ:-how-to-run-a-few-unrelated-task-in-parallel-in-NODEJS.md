Sometimes you just need to run a few totally independent tasks in parallel and your code will wait for all of them to finish and then present the results to browser.

This can be done by using **async.parallel(..) API**.

Here is a short snippet from my code:

```JavaScript
async.parallel([ 
                  function(callback) {
                     //some db queries
                     callback();       
                  },
                  function(callback) {
                     //some db queries
                     callback();       
                  },
                  function(callback) {
                    //some db queries
                    callback();       
                  }
                ], 
                function(err, results) {
                    if (err) {
                      throw err;
                    }
                    //now all parallel task have finished
                    console.log('now all query done, yeah!');
                    res.render('tt1', {devPkg:xxxxxx});               
                });
```