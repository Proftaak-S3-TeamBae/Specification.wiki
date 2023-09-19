## Analysis

### Functional requirements
```
FR-01: The application has a system for authentication and user authorization 
	B-01.1: The user can only login with their credentials 
	B-01.2: The user must confirm the login by opening a link send to their email 

FR-02: The user can add AI systems to their company's list.	 
	B-02.1: The User must be authorized by an admin to add AI systems to their company's list. 
	K-02.1: The User can easily select the systems their company is using. 

FR-03 The user can view a list of the AI systems registered to the company.  
	B-03.1: The system auto-detects AI systems used by the systems linked to the service 
	K-03.1: The system needs to show a clear list of AI systems. 

FR-04 The user can edit the list of AI systems if they have admin privileges 
	B-04.1: The user can only edit the list of AI systems if he has authorization to do it.  
	K-04.1: The system needs to make clear which button is the edit button. 

FR-05 The user can accept services to the register. 
 	B-05.1. The user must be authorized to approve or reject.  

FR-06 The user can accept systems to be sent to the company's registry 
 	B-06.1: The user can only send the list to an AI register if he selected at least 1 system. 
	K-06.1: The user can select multiple or all systems 

```

## Design

