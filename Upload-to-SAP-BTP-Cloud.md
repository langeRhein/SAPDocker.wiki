# Upload to SAP BTP Cloud

## SAP Login
cf7 login -a <API_Endpoint>

user: <SAP Username>

Pw: <SAP Password>

## Upload
cf7 push training --docker-image training/webapp --random-route