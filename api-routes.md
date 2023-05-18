## Data File Routes

- `POST /api/datafiles`: Upload a new data file.
- `GET /api/datafiles/:id`: Get details for a specific data file.
- `DELETE /api/datafiles/:id`: Delete a specific data file.

## Visualization Routes

- `POST /api/visualizations`: Create a new visualization.
- `GET /api/visualizations/:id`: Get details for a specific visualization.
- `PUT /api/visualizations/:id`: Update a specific visualization.
- `DELETE /api/visualizations/:id`: Delete a specific visualization.

## Comment Routes

- `POST /api/comments`: Create a new comment.
- `GET /api/comments/:id`: Get details for a specific comment.
- `PUT /api/comments/:id`: Update a specific comment.
- `DELETE /api/comments/:id`: Delete a specific comment.

## Favorite Routes

- `POST /api/favorites`: Add a visualization to favorites.
- `GET /api/favorites`: Get a list of favorite visualizations for the current user.
- `DELETE /api/favorites/:id`: Remove a visualization from favorites.

## View Routes

- `POST /api/views`: Record a view for a specific visualization.
- `GET /api/views/:id`: Get the number of views for a specific visualization.

