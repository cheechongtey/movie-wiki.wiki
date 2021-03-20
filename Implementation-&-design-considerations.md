## Implementation

#### Redux & Redux Toolkit
Although is not required, but redux is used to have a better statement management for the project instead of using local state. Redux is being used to store the current page, movie list and other callback info from the API. The redux toolkit allows minimal setup to run the redux store    and cleaner code because less code is needed to have a fully functional redux store

#### Testing with Jest and Testing library
Jest and testing library are used for testing tools for this project due to Jest is easy to configure that almost needed minimal configurations and testing tools is installed along with create-react-app. Snapshot testing and unit test are performed in this project.

#### Animation with react spring
React Spring is also used to give more animation to the system to improve the user experience.

#### Using HOC instead of React Hook
HOC for redux is used in this project instead of React Hook like useSelector and useDispatch. It is because HOC is cleaner compare to useSelector and useDispatch approach. All the redux store state are able to access from the props and in one place. Although useSelector has shorter code compare to HOC but HOC is more structured and formatted.


## Design Considerations

#### Display movie details in modal

![Modal Screenshot][modal-screenshot]

The movie details is displayed in the form of modal instead of a new page is because user experience is taking in considerations. Users might wanted to have quick look about the movie details and intended to keep browsing the movie list. So modal would be more user friendly as the user able to close the modal and continue browsing the movie list.

[modal-screenshot]: https://github.com/cheechongtey/movie-wiki/blob/main/Movie%20Details%20Modal.png