Whether you are using Surface, testapp or you are plugging this app into another Django application, the following is a list of instructions to get started using `django-dkron` in your app.

1) Update your `local.env` with these variables:

```
SURF_DKRON_URL=http://localhost:8888/
SURF_DKRON_WEB_PORT=8888
SURF_DKRON_SERVER=true
SURF_DKRON_WEBHOOK_URL=http://localhost:8080/api/dkron/webhook/
SURF_DKRON_TOKEN=xxx
```

`SURF_DKRON_WEBHOOK_URL` should have your Surface (`runserver` or nginx) port

`SURF_DKRON_TOKEN` can be anything you want

1) Run dkron with `python3 manage.py run_dkron`

1) Access dkron dashboard directly at `http://localhost:8888/` or through the link inside Surface / Dkron / `Open dashboard`


For more information on tweaking `dkron`, please read the project specific documentation at [dkron's repository](https://github.com/surface-security/django-dkron)