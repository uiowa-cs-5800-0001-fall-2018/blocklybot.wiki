```javascript
exports.handler = (event, context, callback) => {
    const twilio_request = {}
    const body_array = event.body.split('&')
    for (var i = 0; i < body_array.length; i++){
      var x = body_array[i].split('=')
      twilio_request[x[0]] = x.length > 1 ? decodeURIComponent(x[1]) : null
    }
    console.log(twilio_request)
    
    // TODO look up API key by account sid
    const TWILIO_API_KEY="667b624751c4fd22e9a5c5b1bd2b76fe"
    
    var response_message = `<?xml version="1.0" encoding="UTF-8" ?><Response>`

    // placeholder for javascript from workspace
    // START_CODE_PLACEHOLDER
    if ((twilio_request.Body).toLowerCase() == 'appt') {
      response_message += '<Message>Thanks for scheduling an appointment!</Message>'
      response_message += '<Message>Please respond with the day you would like to schedule your appointment (yyyy-mm-dd)</Message>'
    }
    if ((twilio_request.Body).toLowerCase() != 'appt') {
      response_message += '<Message>Send appt to schedule an appointment.</Message>'
    }   
    // END_CODE_PLACEHOLDER
    response_message += '</Response>'
    
    callback(null, {
      statusCode: 200,
      headers: {"content-type": "application/xml"},
      body: response_message
    })
};
```