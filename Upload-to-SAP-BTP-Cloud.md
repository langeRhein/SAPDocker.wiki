# Upload to SAP BTP Cloud

## SAP Login
cf7 login -a <API_Endpoint>

user: <SAP Username>

Pw: <SAP Password>

## Upload
cf7 push training --docker-image training/webapp --random-route

### Beispiel
https://blogs.sap.com/2018/11/21/can-i-deploy-an-application-using-docker-container-onto-scp-cloud-foundry.-really/