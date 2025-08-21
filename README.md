Steps To Reproduce

Run php artisan route:cache


Open a web browser locally with a URL that includes a subpath, using one of the following methods:

- http://localhost/bug-report/public/

or

- Create a symlink named api pointing to the public Laravel folder, then open http://localhost/api/



The method requestWithoutTrailingSlash inside CompiledRouteCollection remove the last "/" and the route GET "/" does not match
