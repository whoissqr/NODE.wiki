I am trying out unit test: [code](https://github.com/whoissqr/NODE/tree/master/test).

In order to run the unit test, make sure database server and nodemon is started, then open [index.html](https://github.com/whoissqr/NODE/blob/master/test/index.html) in chrome and the unit test will be invoked and results will be rendered in html.

The actual code to implement the test is here: [search_AJAX_spec.js](https://github.com/whoissqr/NODE/blob/master/test/search_AJAX_spec.js)

Over here, we try to send 3 different kinds of sample queries [lotid_search, handlerid_search, teserid_search] to AJAX and verify the returned number of records.

For example, to test out lotid based search,

```JavaScript
 lotid_search: function(target, cb) {
    var self = this;
    var params = {};
    params['type'] = 'lotid';
    params['value'] = '4751770';
    jQuery.support.cors = true;  //magic line to allow CORS
    $.ajax({
      url: 'http://localhost:3000/universalQuery',
      dataType: 'json',
      data: {jsonParams:JSON.stringify(params)},
      success: function(reply) {
        self.count = parseInt(reply['aaData'].length);
        self.status = 'success';
        cb(null, self.count);
      }
    });
  },
```
```JavaScript
  it('should reply an ajax call with lotid', function(done) {
    search.lotid_search('', function(err, count){ 
        expect(count).to.equal(5);
        done();
    });
  });
```