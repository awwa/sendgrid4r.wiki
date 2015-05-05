# Test

## Unit Test
The Unit test do not access SendGrid API.
```
rspec --tag ut
```

## Integration Test
You need to copy .env.example file to .env. Then edit the .env file.
```
cp .env.example .env
vi .env
```
Integration test access SendGrid API and parse the response.
```
rspec --tag it
```

## All Test
```
rspec
```
