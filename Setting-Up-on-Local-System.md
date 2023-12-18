## Getting Started With Local Development


## Installation
* Open Visual Studio and go to Terminal and run the following command
* First check your Python Version installed in your System

```bash
  python --version
```
* You need to create Virtual Environment which is used to manage Python packages for certain project.Using Virtual Environment Avoids installing Python packages globally.

```bash
  python -m venv env
```
* You need to Activate Environment once which is created use below command to activate it
```bash
  env/scripts/activate
```
* Once it is Activated you can Install RASA
```bash
  pip install rasa==2.8.1
```
* After installing RASA you are able to see the Message 'Successful installed'.
* Create a RASA Project 
```bash
    rasa init
```
* Choose your directory where do you want to create project 
![Screenshot_20230203_024408](https://user-images.githubusercontent.com/92524410/216560304-542057f7-4297-4f4a-99a2-624edc08ecc6.png)
* You can able to see project structure of RASA.


* **nlu.yml:**
This file contains the possible messages from the user and the corresponding intent. This file is used for creating the intent classification model. Whenever the user inputs a message, the classification model automatically classifies the intent of the message.
* **Stories.yml:**
It contains different possible sample interactions between the user and the chatbot. With this sample, the bot will get an idea about what would be the possible reply for user input.
* **Domain.yml:**
This file contains different bot responses list all the intents and entities used while creating the nlu.yml file.
* **Actions.py:**
This is the python file to run the custom actions. This file can be used for an API call or database querying. When the action is "action_hello" the above code will execute and dispatches the text "Hello" as a reply.
* **Training:**
Bot as created a Basic project, now we can train our model based on the data that we have provided. RASA will start to train both nlu and core model and then stores the trained model in the models folder by the following command
```bash
  rasa train
```

* RASA will create inital project where you can able to talk to the Bot, When it will ask you to train the Intial Bot: Choose "Yes".

![image](https://user-images.githubusercontent.com/92524410/216561608-b02b5938-8198-4404-96d2-99972584c777.png)

* Model is created Successfully 

![image](https://user-images.githubusercontent.com/92524410/216568087-3b066cfb-7968-4b18-b7bc-abc9b190e649.png)

* Choose 'Yes' to talk to the Chatbot.

![image](https://user-images.githubusercontent.com/92524410/216569130-4f024f5a-3c06-4d3a-b287-97b1fa1cf7f7.png)


- To know more about the usage of the files, i surely recommend you to refer to [RASA Docs](https://rasa.com/docs/rasa/2.x/)