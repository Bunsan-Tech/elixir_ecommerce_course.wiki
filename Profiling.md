# xprof

* [xprof](https://github.com/Appliscale/xprof)

```elixir
# mix.exs

defp deps do
  [
    {:xprof, "~> 2.0.0-rc.5"}
  ]
end
```

Add `favourites.cfg` file in root of the project

Then run application and check the url: [http://localhost:7890/](http://localhost:7890/)

<img width="849" alt="Captura de pantalla 2023-01-30 a la(s) 13 09 28" src="https://user-images.githubusercontent.com/31897278/215571783-29237c1c-4f3c-4217-ab4e-c5310b9ccd15.png">

<img width="847" alt="Captura de pantalla 2023-01-30 a la(s) 13 09 58" src="https://user-images.githubusercontent.com/31897278/215571899-71bb69ef-da8c-412b-96c1-27b5386e8619.png">

# flame_on

* [flame_on](https://github.com/DockYard/flame_on)

```elixir
# mix.exs

defp deps do
  [
    {:flame_on, "~> 0.5.2"}
  ]
end
```

Then add flame_on as a LiveDashboard page or a LiveComponent in your LiveView page

Modify the live_dashboard your router file:
```elixir
live_dashboard "/dashboard",
  metrics: MyAppWeb.Telemetry,
  additional_pages: [
    flame_on: FlameOn.DashboardPage
  ]
```

<img width="846" alt="Captura de pantalla 2023-01-30 a la(s) 13 15 02" src="https://user-images.githubusercontent.com/31897278/215572788-145d59cd-885a-43df-affe-ce0496604c96.png">

You can see this menu in [http://localhost:4000/dashboard/flame_on](http://localhost:4000/dashboard/flame_on)

When you send a request to your application it will looks like this.

<img width="850" alt="Captura de pantalla 2023-01-30 a la(s) 13 16 26" src="https://user-images.githubusercontent.com/31897278/215573094-8a57a40a-0388-4e89-bca8-371e867719cb.png">

# prom_ex
* [prom_ex](https://github.com/akoutmos/prom_ex)
* [prometheus](https://prometheus.io/docs/prometheus/latest/installation/)

Change prometheus.yml file before to start your application.
```yml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: "prometheus"
    scheme: 'http'
    static_configs:
    - targets: ["localhost:4000"]
```

<img width="848" alt="Captura de pantalla 2023-01-30 a la(s) 13 21 32" src="https://user-images.githubusercontent.com/31897278/215574961-c73a333b-6896-4610-9cbf-ac982073bea9.png">

Check the url [http://localhost:9090/targets?search=](http://localhost:9090/targets?search=)
→ you need to see state up. it is very important.

```elixir
mix.exs

defp deps do
  [
    {:finch, "~> 0.10.2"},
    {:plug_cowboy, "~> 2.5.1"},
    {:telemetry, "~> 1.0", override: true},
    {:prom_ex, "~> 1.7.1"}
  ]
end
```

After this you need to run this command.

`mix prom_ex.gen.config --datasource "name of job prometheus"`

* Example

`mix prom_ex.gen.config --datasource prometheus`

This command will generate a file, you will have to edit this file

```elixir
# lib/ecommerce_course/prom_ex.ex
```
| [prom_ex file](https://github.com/Bunsan-Tech/elixir_ecommerce_course/blob/master/lib/ecommerce_course/prom_ex.ex)

And your `config.exs` file

```elixir
config :ecommerce_course, EcommerceCourse.PromEx,
  manual_metrics_start_delay: :no_delay,
  drop_metrics_groups: [],
  grafana: [
    host: "http://localhost:3000",
    # Or authenticate via Basic Auth
    username: "admin",
    password: "admin",
    # Or authenticate via API Token
    auth_token:
      "eyJrIjoidTJhUUhMVTd6eVUwSkJaODY3UEZvWHpoemJRNlRrdVYiLCJuIjoiUHJvbUV4IiwiaWQiOjF9",
    # This is an optional setting and will default to `true`
    upload_dashboards_on_start: true,
    annotate_app_lifecycle: true,
    folder_name: "Todo App Dashboards"
  ]
```

## Credentials

* username: Grafana user
* password: Grafana password
* auth_token: Grafana API KEY

Add this line to your endpoint.ex file

```elixir
# ecommerce_course_web/endpoint.ex

defmodule EcommerceCourseWeb.Endpoint do
  plug PromEx.Plug, prom_ex_module: EcommerceCourse.PromEx
  ...
end
```

Add this line to your application.ex file

```elixir
# ecommerce_course/application.ex

defmodule EcommerceCourse.Application do
  @moduledoc false

  use Application

  @impl true
  def start(_type, _args) do
    children = [
      EcommerceCourse.PromEx,
      ...
    ]

    opts = [strategy: :one_for_one, name: EcommerceCourse.Supervisor]
    Supervisor.start_link(children, opts)
  end
end
```

Check this url when you run your application [http://localhost:4000/metrics](http://localhost:4000/metrics)

## Grafana
Install grafana

* [Grafana](https://grafana.com/docs/grafana/latest/)

Add your api_key
<img width="845" alt="Captura de pantalla 2023-01-30 a la(s) 13 33 01" src="https://user-images.githubusercontent.com/31897278/215577151-2bcf34cd-4d44-4b0e-9d72-1edd952a0930.png">

### Credentials

* KeyName: PromEx
* Role: Admin

Add api key and copy auth_token in your configuration file

<img width="845" alt="Captura de pantalla 2023-01-30 a la(s) 13 34 22" src="https://user-images.githubusercontent.com/31897278/215577509-797d8ca5-9d40-4f55-9423-600ca046456d.png">

Select datasource and search prometheus

<img width="841" alt="Captura de pantalla 2023-01-30 a la(s) 13 34 55" src="https://user-images.githubusercontent.com/31897278/215577619-d42e7c1d-fd41-4e63-af84-43724fd85da4.png">

After that select and fill all information
![prom](https://user-images.githubusercontent.com/31897278/215577782-0358dfc5-9884-4dc6-af06-b72022e30320.png)

# fprof

Run your application and write this on iex terminal

`iex -S mix phx.server`

```elixir
:fprof.trace([:start, {:procs, :all}])
:fprof.trace(:stop)
:fprof.profile
:fprof.analyse([callers: true, sort: :own, totals: true, details: true])
```
