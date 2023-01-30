# Begin

## Branch (Telemetry)
* ecommerce-part2-telemetry-begin

New phoenix application has the dependencies for work with telemetry and some implemented metrics.

```elixir
# mix.exs
defp deps do
  [
    {:telemetry_metrics, "~> 0.6"},
    {:telemetry_poller, "~> 1.0"},
    # We could add other telemetry dep for work with statsd like
    # mix.exs
    {:telemetry_metrics_statsd, "~> 0.6.0"}
  ]
end
```

By default we need to add a telemetry module that will be in charge of the telemetry events
```elixir
# lib/ecommerce_course_web/telemetry
defmodule EcommerceCourseWeb.Telemetry do
  use Supervisor
  import Telemetry.Metrics

  def start_link(arg) do
    Supervisor.start_link(__MODULE__, arg, name: __MODULE__)
  end

  def init(_arg) do
    children = [
      {TelemetryMetricsStatsd, metrics: metrics()}
    ]

    Supervisor.init(children, strategy: :one_for_one)
  end

  defp metrics do
    [
      # Phoenix metrics
      # Database metrics
      # VM Metrics
      # Custom metrics
    ]
  end
end
```

We could catch metrics from requests and manually
```elixir
defp metrics do
  [
    # Phoenix metrics
    summary("phoenix.endpoint.stop.duration",
      unit: {:native, :millisecond}
    ),
    summary("phoenix.router_dispatch.stop.duration",
      unit: {:native, :millisecond},
      tags: [:plug]
    ),

    # Database metrics
    summary("my_app.repo.query.total_time", unit: {:native, :millisecond}),
    summary("my_app.repo.query.decode_time", unit: {:native, :millisecond}),
    summary("my_app.repo.query.query_time", unit: {:native, :millisecond}),
    summary("my_app.repo.query.idle_time", unit: {:native, :millisecond}),
    summary("my_app.repo.query.queue_time", unit: {:native, :millisecond}),

    # VM metrics
    last_value("vm.memory.total", unit: :byte),
    last_value("vm.total_run_queue_lengths.total"),
    last_value("vm.total_run_queue_lengths.cpu"),
    last_value("vm.total_run_queue_lengths.io"),

    last_value("my_app.worker.memory", unit: :byte),
    last_value("my_app.worker.message_queue_len"),

    # Also you can add your custom type of metrics
    counter("custom.request.stop.duration")
  ]
end
```

And the dashboard should display like this:

![custom_metrics](https://user-images.githubusercontent.com/31897278/215567997-547b11f4-de88-4c5a-b3f2-9d39ff2ae3fc.png)

We have to put a name that makes sense to the metric we want to add.

Metrics by default provide 5 metrics types:

* [Telemetry Metrics](https://hexdocs.pm/telemetry_metrics/Telemetry.Metrics.html#module-metrics)

## How metrics are saved
By default we can call the telemetry events from :telemetry.execute, it is recommended to have a module that is general for this type of cases, but as an example in a controller we could have this.

```elixir
# lib/ecommerce_course_web/controllers/item_controller.ex

def index(conn, _params) do
  start = System.monotonic_time()
  items = Items.available_items()
  :telemetry.execute([:phoenix, :request], %{duration: System.monotonic_time() - start}, conn)
  :telemetry.execute([:http, :request, :stop], %{duration: System.monotonic_time() - start})

  render(conn, "index.json", items: items)
end
```

But what about the phoenix or ecto elements?

Code of Phoenix and Ecto
* [Phoenix](https://github.com/phoenixframework/phoenix/blob/d4596650df21e7e0603debcb5f2ad25eb9ac082d/lib/phoenix/router.ex#L357)
* [Ecto](https://github.com/elixir-ecto/ecto/blob/689792b8fd6ed4f8b05d4683a119ec3a4234c531/lib/ecto/repo.ex#L107)

## Add module for manage telemetry events
```elixir
# lib/ecommerce_course/metrics/metrics.ex
defmodule EcommerceCourse.Metrics.Metrics do
  alias EcommerceCourse.Metrics.Telemetry

  defmacro __using__(_opts) do
  end

  defmacro count do
    quote do
      function = __ENV__.function |> elem(0)

      Telemetry.emit_metric(function, %{count: 1})
    end
  end
end
```

Module for execute telemetry functions

```elixir
# ecommerce_course/metrics/telemetry.ex
defmodule EcommerceCourse.Metrics.Telemetry do
  @moduledoc """
  Metrics Telemetry.Call telemetry.
  """
  require Logger

  def emit_metric(function, metrics \\ %{}) do
    :telemetry.execute([:ecommerce_course] ++ [:orders, function], metrics)
  end
end
```

Orders module 
```elixir
# ecommerce_course/orders/orders.ex

use EcommerceCourse.Metrics.Metrics
alias EcommerceCourse.Metrics.Metrics

def create_order(attrs \\ %{}, payment_info_params) do
  Metrics.count()
  payment_info = Utils.transform_string_map(payment_info_params)
  attrs = Utils.transform_string_map(attrs)

  attrs
  |> Order.create_changeset()
  |> Repo.insert!()
  |> Repo.preload([:user, :contact_info, [cart: :items]])
  |> Checkout.submit_order(payment_info)
end
```