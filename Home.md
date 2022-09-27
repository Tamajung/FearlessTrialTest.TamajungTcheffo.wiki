Welcome to the FearlessTrialTest.TamajungTcheffo wiki!

1. Integrate the API gateway with hello Lambda by pointing to the API gateway id created "aws_apigatewayv2_api.main.id". Then use hello Lambda ARN.
2. Use aws proxy and POST request to forward requests from API Gateway to Lambda.
3. Specify the type of request to pass to created lambda"aws_apigatewayv2_integration.lambda_hello.id". Use "HTTP GET Method and /hello endpoint."
4. Grant permission to the Api Gateway to invoke Lambda function. "apigateway.amazonaws.com"
5. Print the URL to the console to invoke Lambda function, then go back to the terminal and apply terraform

•	HOSTLIST: a comma separated string of hostnames to validate, and
•	EXPIRY_BUFFER: an int that represents the days prior to expiration that the script will alert for, ie alert if the expiration is within EXPIRY_BUFFER days.
5. create iam role for "SSLexpiryrole" and provide Lambda access to SSL and use it to invoke cloudwatch to check certification expiration date and notify user when the expiration date has passed.

