# Specifications and types

## Branch
* ecommerce_specifications_and_types

Typespecs are not only useful to developers as additional documentation. The Erlang tool [Dialyzer](http://www.erlang.org/doc/man/dialyzer.html), for example, uses typespecs in order to perform static analysis of code.

## Installation of dialyxir
* [Dialyxir](https://github.com/jeremyjh/dialyxir)

Mix tasks to simplify use of Dialyzer in Elixir projects.

```elixir
def project do
  [
    dialyzer: [
      flags: [:unmatched_returns, :error_handling, :underspecs, :unknown],
      # If we want to ignore directories or files we could add this line and file
      ignore_warnings: ".dialyzer_ignore.exs",
      list_unused_filters: true
    ]

  ]
end

defp deps do
  [
    {:dialyxir, "~> 1.1.0", only: [:dev], runtime: false}
  ]
end
```

## Using

```elixir
defmodule QuietCalculator do
  @spec add(number, number) :: number
  def add(x, y), do: make_quiet(LousyCalculator.add(x, y))

  @spec make_quiet(LousyCalculator.number_with_remark) :: number
  defp make_quiet({num, _remark}), do: num
end
```

[On the ecommerce_course project](https://github.com/Bunsan-Tech/elixir_ecommerce_course/blob/master/lib/ecommerce_course/orders/checkout.ex)

# Behaviours

## Branch
* ecommerce-behviours

Behaviours provide a way to:

* define a set of functions that have to be implemented by a module;
* ensure that a module implements all the functions in that set.

## Defining behaviours

```elixir
defmodule EcommerceCourse.Orders.OrderAPI do
  alias Ecto.UUID
  alias Ecto.Changeset
  alias EcommerceCourse.Orders.{ContactInfo, Order}

  # Order callbacks
  @callback list_orders() :: list(Order.t())
  @callback get_order!(id :: UUID.t()) :: Order.t()
  @callback create_order(attrs :: map(), payment_info_params :: map()) ::
              {:ok, Order.t()} | {:error, Changeset.t()}
  @callback update_order(order :: Order.t(), attrs :: map()) ::
              {:ok, Order.t()} | {:error, Changeset.t()}
  @callback delete_order(order :: Order.t()) :: {:ok, Order.t()} | {:error, Changeset.t()}
  @callback change_order(attrs :: map()) :: Changeset.t()

  # Contact info callbacks
  @callback get_contact_info!(id :: UUID.t()) :: ContactInfo.t()
  @callback create_contact_info(attrs :: map()) ::
              {:ok, ContactInfo.t()} | {:error, Changeset.t()}
  @callback update_contact_info(contact_info :: ContactInfo.t(), attrs :: map()) ::
              {:ok, ContactInfo.t()} | {:error, Changeset.t()}
  @callback delete_contact_info(contact_info :: ContactInfo.t()) ::
              {:ok, ContactInfo.t()} | {:error, Changeset.t()}
  @callback change_contact_info(attrs :: map()) :: Changeset.t()
end
```

We implement the behaviour for the [orders module](https://github.com/Bunsan-Tech/elixir_ecommerce_course/blob/master/lib/ecommerce_course/orders/orders.ex)

### Example of using implement behaviour

```elixir
defmodule EcommerceCourse.Orders do
  alias EcommerceCourse.Orders.OrderAPI

  # Implementing the OrderAPI behaviour
  @impl OrderAPI
  def create_order(attrs \\ %{}, payment_info_params) do
    Metrics.count()
    payment_info = to_map(payment_info_params)
    attrs = to_map(attrs)

    attrs
    |> Order.create_changeset()
    |> Repo.insert!()
    |> Repo.preload([:user, :contact_info, [cart: :items]])
    |> Checkout.submit_order(payment_info)
  end
end
```

# Protocols

## Branch
* ecommerce_protocols

Protocols are a mechanism to achieve polymorphism in Elixir when you want behaviour to vary depending on the data type.

## Implementing

For example on the ecommerce_course we add a protocol to transform data to atom_map so, we needed to add a protocol:

```elixir
defprotocol EcommerceCourse.ToMap do
  @fallback_to_any true
  def to_map(value)
end
```

And the logic for implement this protocol

```elixir
defmodule EcommerceCourse.Protocols.ToMap do
  @moduledoc """
  Transform data to map
  """
  defimpl EcommerceCourse.ToMap, for: [Map, Any] do
    alias EcommerceCourse.ToMap
    alias EcommerceCourse.ToAtom

    def to_map(value) when is_struct(value), do: value

    def to_map(map) when is_map(map) do
      Enum.reduce(map, %{}, fn {key, value}, acc ->
        Map.put(acc, ToAtom.to_atom(key), ToMap.to_map(value))
      end)
    end

    def to_map(value), do: value
  end
end
```

By default we need to put an specific type but if we want to catch any kind of type we could add the `Any` type and `@fallback_to_any true` in our protocol

## Using

For use this protocol we need to import in the module that we want to use it

```elixir
# lib/ecommerce_course/orders/orders.ex

defmodule EcommerceCourse.Orders do
  import EcommerceCourse.ToMap

  @impl OrderAPI
  def create_order(attrs \\ %{}, payment_info_params) do
    Metrics.count()
    # Use it by to_map function
    payment_info = to_map(payment_info_params)
    attrs = to_map(attrs)

    attrs
    |> Order.create_changeset()
    |> Repo.insert!()
    |> Repo.preload([:user, :contact_info, [cart: :items]])
    |> Checkout.submit_order(payment_info)
  end
end
```

# Boundaries

## Branch
* ecommerce_boundaries

Boundary is a library which helps managing and restraining cross-module dependencies in Elixir projects. A few examples of the things you can do with boundary include:

* Prevent invocations from the context layer to the web layer
* Prevent invocations from the web layer to internal context modules
* Prevent usage of Phoenix and Plug in the context layer
* Limit usage of Ecto in the web layer to only Ecto.Changeset
* Allow :mix modules to be used only at compile time

## Installation

```elixir
defmodule Ecommerce.MixProject do
  def project do
    [
      compilers: [:boundary, :phoenix] ++ Mix.compilers(),
      boundary: boundary()
    ]
  end

  defp deps do
    [
      {:boundary, "~> 0.9", runtime: false}
    ]
  end

  defp boundary do
    [
      default: [
        check: [
          apps: [:phoenix, :ecto, {:mix, :runtime}]
        ]
      ]
    ]
  end
end
```

The following code defines boundaries for a typical Phoenix based project generated with mix phx.new.

```elixir
defmodule MySystem do
  use Boundary, deps: [], exports: []
  # ...
end

defmodule MySystemWeb do
  use Boundary, deps: [MySystem], exports: [Endpoint]
  # ...
end

defmodule MySystem.Application do
  use Boundary, top_level?: true, deps: [MySystem, MySystemWeb]
  # ...
end
```

For our ecommerce_course project you could check the boundaries of all project on this [branch](https://github.com/Bunsan-Tech/elixir_ecommerce_course/tree/ecommerce_boundaries/lib)