(I will be updating this as I go along //basickarl)

### Serve files
Serves static files

Install: `npm install lasso`

Use (with babel):
```
import lasso_middleware from 'lasso/middleware';
app.use(lasso_middleware.serveStatic(__dirname + '/static'));
```