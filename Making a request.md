# Steps to make a API request

## Before making your API calls, you need to install the required packpages for anthropic.
 - First, install the necessary dependecies in your Jupyter notebbok: 

```bash
%pip install "anthropic<1" python-dotenv
```
 - Next, creat a .env file:

```bash
ANTHROPIC_API_KEY="your_api_key"
```

 - Load the environment variables and crate your API client:

```python
from dotenv import load_dotenv
load_dotenv()

from anthropic import Anthropic

client = Anthropic()
model = "claude-opus-5-5"
```
## The Create Function
 - The core of making API request is the **client.messages.create()** function. This function requires three key parameters:
     - Name of the model to use for generating text: 
     **model = "claude-sonnet-5-5"**
     - Caps the çength od the response to 1000 tokens: 
     **max_tokens = 1000**
     - Input to the model: 
     **messages = []**

## Understanding Messages
 - Messages represent the conversation between you and Claude, similar to a chat application. There are two types of messages:
     - User messages - Content you want to send to Claude (written by client)
     - Assistant messages - Responses that Claude has generated
 - Each message is a dictionary with a **role** and **content**

## Exemple - Making Your First Request
```python
message = client.messages.create(
    model=model,
    max_tokens=1000,
    messages=[
        {
            "role": "user",
            "content": "Oque é rede neural? Responda em apenas uma frase."
        }
    ]
) 
```
## Extracting the Response
 - The response object contains a lot of information, but you usually just want the generated text. Acess it using
```python
message.content[0].text
```