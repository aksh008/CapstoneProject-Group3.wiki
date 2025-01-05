Welcome to the CapstoneProject-Group3 wiki!

# CapstoneProject-Group3
# Project Name :  Plant Disease Detection
# Harit Bot - www.haritbot.com/

Capstone Project for AIMLOps by Group 3 , Plant Disease Detection.
 
### Project Flow
<img width="594" alt="image" src="https://github.com/aksh008/CapstoneProject-Group3/blob/main/pd-7.png">

### High level Architecture

<img width="563" alt="Architecture-HaritBot" src="https://github.com/user-attachments/assets/b84ddda3-d5f3-492f-9a11-6fd96b1e9955" />


### Model Training Testing Pipeline flow


![CICD-FLow](https://github.com/user-attachments/assets/96665d4c-45e7-4fcd-957c-9d6e242b8226)


#### Steps to run app on local dev box :
1. create virtual env 
2. install requirement.txt (including .whl file -generated form python build command ran on harit model)
3. create new file by name `.env` and store openai and literalai api key as key value pair (optionallly pass key values in command line) 
    Ex:
5. Traverse to hait_model_api folder and run command `python app/main.py` 
6. localhost:8000/chainlit/ (for UI) , localhost:8000/metrics/ (for Prometheus metrics).
7. Docker steps after model is trained and h5 file is copied from trained model to api folder
   
   a. ` docker build -t harit_model_api .`
    
   b. to pull existing trained model from docker repo ` docker pull aksh008/harit-chainlit`
   
   c. Run docker image pulled from repo -  `docker run -e LITERAL_API_KEY='xxxxxxxxx' -e OPENAI_API_KEY='yyyyyy' -it -d -p 8000:8000 aksh008/harit-chainlit`
   

###### Note:
 Literal ai to store user feedback (https://www.literalai.com/) 
  - Creds shared on demand 

#### Setting up Clear ML on local dev box
1. Install clear ML
    `pip install clearml`
2. run command
    `clearml-init`
3. Add configurations as follow: 
    api {
        web_server: https://app.clear.ml/
        api_server: https://api.clear.ml
        files_server: https://files.clear.ml
        credentials {
            "access_key" = "XXX" 
            "secret_key" = "XXX"
        }
    }
##### Steps to get access_key and secret_key from ClearML
1. Log in to your ClearML account at [app.clear.ml.](https://app.clear.ml/)
2. Navigate to Settings > Profile.
3. In the API workspace section, Access Key and secret details should be present if not create new credentials
4. Copy these keys and update configuration mentioned in previous step

#### Steps to upload Data set
Clone the repo.

upload the new image in Dataset folder in Harit Model Folder.
Ensure to upload in the respective Train, Test, Validate folder with correct nomenclature.
Image should be of .JPG, .PNG type.
Image Name Nomenclature must be- **{Plant Name}_{Disease Name}  or {Plant Name}_{Healthy} **

1. Think about retraining plan - based on data set changes or user feedback
2. Local language support in UI

##### Steps for setting python 3.11 version on Codespace
https://docs.github.com/en/codespaces/setting-up-your-project-for-codespaces/adding-a-dev-container-configuration/setting-up-your-python-project-for-codespaces

##### Docker steps 
1. To build after .h5 is copied to api foler - `docker build -t harit_model_api .`

