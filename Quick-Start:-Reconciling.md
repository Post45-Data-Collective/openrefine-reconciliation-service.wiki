
# Start new project with tab delimited file (CSV,TSV)

With OpenRefine running head to [127.0.0.1:3333](http://127.0.0.1:3333/)

<img width="926" height="549" alt="image" src="https://github.com/user-attachments/assets/f81bbc54-ae54-4504-9f04-9b20c9a10f14" />

Click Choose File and select the CSV or TSV file you want to reconcile. Click Create Project

<img width="358" height="114" alt="image" src="https://github.com/user-attachments/assets/735ea0a8-db5d-40e0-b9b3-0903f668e984" />

For example this is what my project looks like:

<img width="1720" height="718" alt="image" src="https://github.com/user-attachments/assets/f823d37c-74aa-489e-a8da-bc33882ee444" />

For whatever column your titles are in you want to duplicate them so you save the orginal value. In this case the title is in "shorttitle"
So I click the drop down in that column and select Edit column -> Add column based on this column

<img width="402" height="426" alt="image" src="https://github.com/user-attachments/assets/e26c61af-9e58-4d01-a5db-f01847d7733f" />

All we need to do is come up with a new column name, here I typed in "google books" and clicked OK:

<img width="723" height="528" alt="image" src="https://github.com/user-attachments/assets/1335d34a-de31-4a96-97e3-950da7488d89" />

Now we have two columns with titles, one to reconcile and the other to keep the original value.

Now click the column drop down and select reconcile -> start reconciling

<img width="318" height="448" alt="image" src="https://github.com/user-attachments/assets/58e528bb-56b0-4b8f-bd38-def96a7b77e4" />

If you have not setup the reconciliation service in Openrefine yet it will look something like this:

<img width="904" height="620" alt="image" src="https://github.com/user-attachments/assets/203e1d6f-0182-46af-8dfd-0725f1f54e57" />


Click "Add standard service" and enter `http://127.0.0.1:5001/api/v1/reconcile`

<img width="906" height="302" alt="image" src="https://github.com/user-attachments/assets/c16a35df-1fb4-489d-9f19-f2d0b59d113b" />

And click Add service

Now it should look like this:

<img width="904" height="332" alt="image" src="https://github.com/user-attachments/assets/c69d9721-dc40-4922-b521-746dd337ef89" />

Click next.

In this screen you need to select the service you want to use and any other fields you are passing to the service to help:

<img width="907" height="590" alt="image" src="https://github.com/user-attachments/assets/bebbb277-7467-4747-9f05-3700ec61d011" />


These are the services, in our case we are going to use google books:

<img width="236" height="323" alt="image" src="https://github.com/user-attachments/assets/2af122a9-9868-487a-866d-ecda39170c28" />

On the right are the columns in your project. For Titles you can really only send along an author name to help reconcile so if one of the columns has author in it click in the "As property" field.

<img width="478" height="327" alt="image" src="https://github.com/user-attachments/assets/2377d7d8-364d-4fd6-800b-34f933a02237" />

If you press "A" you will see the options you can send this data as to the service to help it:

<img width="424" height="319" alt="image" src="https://github.com/user-attachments/assets/a229770d-80d0-47d1-9cf7-ea188c923e31" />

You want to pick the option that best represents the data in your column:

* Uncontrolled Contributor (First Last) -> This means a name like "Jane Smith" uncontrolled means it is not an authorized heading.
* Uncontrolled Contributor (Last, First) -> This means a name in the form "Smith, Jane"
* Work Year Published -> This is only for non-cluster mode configuration
* Contributor Controlled (Last, First, ####-####) -> This means authorized heading in the form "Smith, Jane 1900-1980"
* Associated Title -> This is only for Name -- VIAF Personal
* Birth Year -> This is only for Name -- VIAF Personal 

My column has names, in the format "Smith, Jane" so I selected Uncontrolled Contributor (Last, First) for that column:
<img width="305" height="300" alt="image" src="https://github.com/user-attachments/assets/7bb99740-7303-417a-8e11-98d649d6b750" />

Okay then we click "Start reconciling"

You will see the progress at the top of the screen:

<img width="444" height="83" alt="image" src="https://github.com/user-attachments/assets/6b638166-435c-4583-a383-4ba11f47f7eb" />

Then you will see the column transform into a list like this:

<img width="186" height="742" alt="image" src="https://github.com/user-attachments/assets/0736adeb-f928-4cbb-9179-727d54679c3e" />


If you click on a cluster link it will open in a new window. See the next section on Clustering.













