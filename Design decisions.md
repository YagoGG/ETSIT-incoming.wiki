Many factors have been taken into account for designing this application, but
the most important one is probably **maintainability**.

To guarantee it we decided that the framework stack should be widely known
(preferrably also within our School's study plans), and the codebase must be
well-documented and newcomer-friendly.

That is why most of the project is similar to the ones used in CORE (_Network
Computing_, GITST). The server is powered by **Node.js** + **Express**, and it
is supported by a relational database handled with **Sequelize** as the ORM.

**Server-side rendering** was chosen taking into consideration the unlikeliness
that other applications need to extract data from this application, and that
this rendering is slightly more intuitive for newcomers.

Nevertheless, and as well for the sake of guaranteeing the app's
sustainability, the chosen template engine is **React**.

React is highly extensible and flexible, and even though it was initially
designed for the client, it is fully compatible with server-side rendering. And
if the app ever has to move the rendering to the client side, the switch should
be as simple as creating REST API endpoints that return the same contents as
the app's controllers.
