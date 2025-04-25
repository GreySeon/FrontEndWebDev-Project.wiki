Welcome to the FrontEndWebDev-Project wiki! This is my university project for Front End Web Development, for which I had to develop a PWA (Progressive Web Application) of my choice. I've chosen to do it for Tribal Running - organisation in which I take part as an athlete & volunteer. This PWA is developed using Angular (v19.2.9) & Ionic frameworks (v7.2.0) in Visual Studio Code. It features 3 pages, each with a side menu: "About", "Events" & "Photos". Unfortunately, I didn't have time to finish "Photos" page.

I had next requirements to fulfill:
1. The built-in Data Binding properties – e.g., interpolation, two-way data binding.
2. Implement Angular Router to enable navigation between different views within your
application.
3. Use of at least one Ionic Native/Capacitor plugin that will run on a mobile device and
Windows desktop.
4. Read JSON data from an external URL using an Observable and the provideHttpClient
from @angular/common/http.
5. Data Persistence using the IonicStorageModule from @ionic/storage-angular

I managed to implement everything except data persistance as I ran into problems with Storage module which I couldn't resolve in time. Navigation between pages is done using pre-generated side menu which I altered for a better use. For the plugins I used Browser plugin in "About" page which redirects the user to it after they click one of the social media buttons. I also had to create my own JSON api for the "Events" page with information about upcoming & past events. Everything is well documented using comments & GitHub. I have created commits each time I have finished a part of the task. You can see the history of my commits in the repository.
