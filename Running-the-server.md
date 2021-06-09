### Running this server in a laptop
To run the server, follow these simple steps:
1. Copy example.env to .env
```
cp example.env .env
```
3. Write environment value to .env or os environment
```
nano .env
or
export FIREBASE_CREDENTIAL=''
export FIREBASE_CONFIG=''
```
4. Run server
```
go run main.go
```
#### Note
FIREBASE_CREDENTIAL must be double encoded json text.
All config can be set with environment values.


### Running this server in a docker container
To run the server in a docker container
```
docker build --network=host -t gen .
```
Once image is built use
```
docker run --rm -it gen 
```
#### Note
This method is not tested yet.
Please contribute if you know well!

## References
### Command
```openapi-generator-cli generate -i potato.yaml -g go-server --additional-properties=packageName=potato```
