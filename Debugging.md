Debugging features are enabled in the binding editor if a valid debug object is selected in the blueprint editor. In this screenshot, PIE is running and there's only 1 instance of the blueprint:

![image](https://user-images.githubusercontent.com/1893819/222994870-9fd42ee8-51bf-45b4-8042-bc6bff75d0fa.png)


If we select that instance, we can now hover pins in our bindings to view their current value:

![image](https://user-images.githubusercontent.com/1893819/222994950-95c3069d-4ab8-48c7-8c97-317af186ff7d.png)

To see the values of multiple pins at once, pins can be "watched" by right-clicking the pin and selecting "Add to Watch List" which will add them to the "Watched Pins" section of the binding editor:

![UnrealEditor_FmTLr1HYw8](https://user-images.githubusercontent.com/1893819/222996009-88f91817-087c-4244-aaf6-561053c2cfef.gif)

This will display the real-time value of the pins and stay up to date as the value changes:

![UnrealEditor_RwL5a7Q0Bn](https://user-images.githubusercontent.com/1893819/222996025-e7f47d39-72c5-43b7-b1c2-4f419b7df265.gif)

Complex types (Structs, Objects, Arrays, Maps, Sets) can be expanded recursively to inspect the values of their children:

![UnrealEditor_1RbmTwL3eL](https://user-images.githubusercontent.com/1893819/222996089-8f4d4456-01a4-4922-a8bb-abc80ffa0a6e.gif)


