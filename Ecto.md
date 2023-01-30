* [Begin](#Begin)
  * [Branch](#Branch)
  * [Tables](#Tables)
  * [Migrations](#Migrations)
* [Learning](#Learning)
  * [Migrations for associations](#associations_migrations)

# Begin

## Branch
* ecommerce-part-1-ecto-begin

### Tables
| Table name | Fields | Table name | Fields |
|------------|--------|------------|--------|
| items      | * id <br /> * name <br /> * quantity <br /> * price <br /> * description <br /> * image <br /> * sku <br /> * inventory_updated_add| addresses | * id <br /> * country_code <br /> * postal_code <br /> * street <br /> * neighborhood <br /> * reference |
| users      | * id <br /> * username <br /> * password <br /> * email <br /> * last_logged_in | contact_info | * id <br /> * email <br /> * phone |
| orders     | * id <br /> * price <br /> * status <br /> * location <br /> * delivery_date | carts | * id |

## Migrations

* Gen migration

### items

`mix ecto.gen.migration create_items`

```elixir
defmodule EcommerceCourse.Repo.Migrations.CreateItems do
  use Ecto.Migration

  def up do
    create table(:items, primary_key: false) do
      add :id, :uuid, primary_key: true, null: false
      add :name, :string
      add :quantity, :integer
      add :price, :float
      add :description, :string
      add :image, :string
      add :sku, :string
      add :inventory_updated_add, :utc_datetime_usec

      timestamps()
    end
  end

  def down do
    drop table(:items)
  end
end
```

### users

`mix ecto.gen.migration create_users`

```elixir
defmodule EcommerceCourse.Repo.Migrations.CreateUsers do
  use Ecto.Migration

  def up do
    create table(:users, primary_key: false) do
      add :id, :uuid, primary_key: true, null: false
      add :username, :string
      add :password, :string
      add :email, :string
      add :last_logged_in, :utc_datetime_usec

      timestamps()
    end
  end

  def down do
    drop table(:users)
  end
end
```

### orders

`mix ecto.gen.migration create_orders`

```elixir
defmodule EcommerceCourse.Repo.Migrations.CreateOrders do
  use Ecto.Migration

  def up do
    create table(:orders, primary_key: false) do
      add :id, :uuid, primary_key: true, null: false
      add :price, :float
      add :status, :string
      add :location, :string
      add :delivery_date, :utc_datetime_usec

      timestamps()
    end
  end

  def down do
    drop table(:orders)
  end
end
```

### contact_info

`mix ecto.gen.migration create_contact_info`

```elixir
defmodule EcommerceCourse.Repo.Migrations.CreateContactInfo do
  use Ecto.Migration

  def up do
    create table(:contact_info, primary_key: false) do
      add :id, :uuid, primary_key: true, null: false
      add :email, :string
      add :phone, :string

      timestamps()
    end
  end

  def down do
    drop table(:contact_info)
  end
end
```

### addresses

`mix ecto.gen.migration create_addresses`

```elixir
defmodule EcommerceCourse.Repo.Migrations.CreateAddresses do
  use Ecto.Migration

  def up do
    create table(:addresses, primary_key: false) do
      add :id, :uuid, primary_key: true, null: false
      add :country_code, :string
      add :postal_code, :string
      add :street, :string
      add :neighborhood, :string
      add :reference, :string

      timestamps()
    end
  end

  def down do
    drop table(:addresses)
  end
end
```

### carts

`mix ecto.gen.migration create_carts`

```elixir
defmodule EcommerceCourse.Repo.Migrations.CreateCarts do
  use Ecto.Migration

  def up do
    create table(:carts, primary_key: false) do
      add :id, :uuid, primary_key: true, null: false

      timestamps()
    end
  end

  def down do
    drop table(:carts)
  end
end
```

### unique index into items table

`mix ecto.gen.migration add_unique_index_to_items_table`

```elixir
defmodule EcommerceCourse.Repo.Migrations.AddUniqueIndexToItemsTable do
  use Ecto.Migration

  def up do
    create unique_index(:items, :sku)
  end

  def down do
    drop index(:items, [:sku])
  end
end
```

### Bulk upload

| [Bulk upload file](https://github.com/Bunsan-Tech/elixir_ecommerce_course/blob/ecommerce-part1-ecto-begin/lib/ecommerce_course/items/bulk_upload.ex)

# Learning

## Branch
* ecommerce-part1-ecto-associations

### associations_migrations 

`mix ecto.gen.migration address_belongs_to_user`

```elixir
# priv/repo/migrations/20230106170846_address_belongs_to_user.ex
def up do
  alter table(:addresses) do
    add :user_id, references(:users, type: :uuid), null: false
  end
end

def down do
  alter table(:addresses) do
    remove(:user_id)
  end
end

# lib/ecommerce_course/addresses/address.ex

alias EcommerceCourse.Users.User

@foreign_key_type Ecto.UUID
schema "addresses" do
  field :country_code, :string
  field :neighborhood, :string
  field :postal_code, :string
  field :reference, :string
  field :street, :string

  belongs_to :user, User

  timestamps()
end
```

`mix ecto.gen.migration contact_info_belongs_to_address`

```elixir
# priv/repo/migrations/20230106171609_contact_info_belongs_to_address.exs

def up do
  alter table(:contact_info) do
    add :address_id, references(:addresses, type: :uuid), null: false
  end
end

def down do
  alter table(:contact_info) do
    remove(:address_id)
  end
end

# lib/ecommerce_course/orders/contact_info.ex

alias EcommerceCourse.Addresses.Address

@foreign_key_type Ecto.UUID
schema "contact_info" do
  field :email, :string
  field :phone, :string

  belongs_to :address, Address

  timestamps()
end
```

mix ecto.gen.migration create_carts_items
```elixir
# priv/repo/migrations/20230106172240_create_carts_items.exs
def up do
  create table(:cart_items, primary_key: false) do
    add :id, :uuid, primary_key: true, null: false
    add :quantity, :integer, null: false
    add :price, :float
    add :cart_id, references(:carts, type: :uuid), null: false
    add :item_id, references(:items, type: :uuid), null: false
  end

  create unique_index(:cart_items, [:cart_id, :item_id])
end

def down do
  drop index(:cart_items, [:cart_id, :item_id])
  drop table(:cart_items)
end


# lib/ecommerce_course/carts/cart_item.ex

defmodule EcommerceCourse.Carts.CartItem do
  use Ecto.Schema
  import Ecto.Changeset

  alias EcommerceCourse.Carts.Cart
  alias EcommerceCourse.Items.Item

  @foreign_key_type Ecto.UUID
  @primary_key {:id, :binary_id, autogenerate: true}
  schema "cart_items" do
    field :quantity, :integer
    field :price, :float

    belongs_to :cart, Cart
    belongs_to :item, Item
  end
end
```

`mix ecto.gen.migration order_belongs_to_cart`
`mix ecto.gen.migration order_belongs_to_contact_info_user`
```elixir
# priv/repo/migrations/20230106172808_order_belongs_to_cart.exs
def up do
  alter table(:orders) do
    add :cart_id, references(:carts, type: :uuid), null: false
  end
end

def down do
  alter table(:orders) do
    remove(:cart_id)
  end
end

# priv/repo/migration/20230106173536_order_belongs_to_contact_info_user.exs
def change do
  alter table(:orders) do
    add :contact_info_id, references(:contact_info, type: :uuid), null: false
    add :user_id, references(:users, type: :uuid), null: false
    add :payment_info, :map
  end
end

def down do
  alter table(:orders) do
    remove(:contact_info_id)
    remove(:user_id)
    remove(:payment_info)
  end
end

# lib/ecommerce/course/orders/payment_info.ex
defmodule EcommerceCourse.Orders.PaymentInfo do
  use Ecto.Schema

  import Ecto.Schema
  import Ecto.Changeset

  embedded_schema do
    field :payment_method, Ecto.Enum,
      values: [:credit_card],
      default: :credit_card

    field :last_four, :string
    field :amount, :float
    field :email, :string
  end

  @required_fields ~w(payment_method)a
  @optional_fields ~w(last_four unique_number_identifier payment_type email)a

  def changeset(payment_info \\ %__MODULE__{}, attrs) do
    payment_info
    |> cast(attrs, @required_fields ++ @optional_fields)
  end
end

# lib/ecommerce_course/orders/order.ex
defmodule EcommerceCourse.Orders.Order do
  use Ecto.Schema
  import Ecto.Changeset

  alias EcommerceCourse.Users.User
  alias EcommerceCourse.Carts.Cart
  alias EcommerceCourse.Orders.{ContactInfo, PaymentInfo}

  @foreign_key_type Ecto.UUID
  @primary_key {:id, :binary_id, autogenerate: true}
  schema "orders" do
    field :delivery_date, :utc_datetime_usec
    field :location, :string
    field :price, :float
    field :status, :string

    belongs_to :contact_info, ContactInfo
    belongs_to :user, User
    belongs_to :cart, Cart
    embeds_one(:payment_info, PaymentInfo, on_replace: :update)

    timestamps()
  end
end
```

`mix ecto.gen.migration add_index_to_items_table`
```elixir
defmodule EcommerceCourse.Repo.Migrations.AddIndexToItemsTable do
  use Ecto.Migration

  def up do
    create index(:items, [:name])
    create index(:items, [:name, :sku])
  end

  def down do
    drop index(:items, [:name])
    drop index(:items, [:name, :sku])
  end
end
```

`mix ecto.gen.migration add_index_to_orders_table`
```elixir
defmodule EcommerceCourse.Repo.Migrations.AddIndexToOrdersTable do
  use Ecto.Migration

  def up do
    create index(:orders, [:updated_at, :status])
    create index(:orders, [:price])
    create index(:orders, [:delivery_date])
  end

  def down do
    drop index(:orders, [:updated_at, :status])
    drop index(:orders, [:price])
    drop index(:orders, [:delivery_date])
  end
end
```

`mix ecto.gen.migration cart_belongs_to_user`
```elixir
defmodule EcommerceCourse.Repo.Migrations.CartBelongsToUser do
  use Ecto.Migration

  def up do
    alter table(:carts) do
      add :user_id, references(:users, type: :uuid), null: false
    end
  end

  def down do
    alter table(:carts) do
      remove(:user_id)
    end
  end
end

# lib/ecommerce_course/carts/cart.ex

alias EcommerceCourse.Items.Item

schema "carts" do
  belongs_to :user, User
  has_many :items, CartItem
  has_one :order, Order

  timestamps()
end
```

## Branch
* ecommerce-part1-ecto-multi

```elixir
# lib/ecommerce_course/utils.ex
defmodule EcommerceCourse.Utils do
  @moduledoc """
  Utils for EcommerceCourse project
  """

  def transform_string_map(map) do
    Enum.reduce(map, %{}, fn {key, value}, acc ->
      Map.put(acc, String.to_atom(key), transfom_value(value))
    end)
  end

  defp transfom_value(value) when is_struct(value) do
    value
  end

  defp transfom_value(value) when is_map(value) do
    transform_string_map(value)
  end

  defp transfom_value(value), do: value
end
```

Multi for validation on create addresses and contact_info
```elixir
# lib/ecommerce_course/orders/orders.ex
def create_contact_info(attrs \\ %{}, user) do
  attrs = Utils.transform_string_map(attrs)
  address = Map.put(attrs.address, :user_id, user.id)

  Multi.new()
  |> Multi.insert(:address, Address.create_changeset(address))
  |> Multi.insert(:contact_info, fn %{address: address} ->
    contact_info = contact_info_structure(attrs, address)

    ContactInfo.create_changeset(contact_info)
  end)
  |> Repo.transaction()
end
```

Multi for checkout logic
```elixir
defmodule EcommerceCourse.Checkout do
  @moduledoc """
  Checkout logic
  """

  alias Ecto.Multi
  alias EcommerceCourse.Orders.Order
  alias EcommerceCourse.Items.Item
  alias EcommerceCourse.Repo

  def submit_order(%Order{cart: %{items: []}}, _payment_info) do
    {:error, "Empty cart"}
  end

  def submit_order(order, payment) do
    with :ok <- validate_phone(order),
         {:ok, order} <- verify_order(order, payment) do
      {:ok, order.update_payment_info}
    end
  end

  defp validate_phone(%{contact_info: %{phone: phone}}) when is_binary(phone) do
    :ok
  end

  defp validate_phone(_order), do: {:error, "Phone number required for checkout"}

  defp verify_order(order, payment) do
    Multi.new()
    |> Multi.update(:order, Order.update_changeset(order, %{status: "in_process"}))
    |> Multi.merge(fn _something ->
      order
      |> Repo.preload(cart: [items: :item])
      |> apply_inventory_reductions()
    end)
    |> Multi.run(:update_payment_info, fn repo, %{order: order} ->
      order = Repo.preload(order, cart: [items: :item])
      save_payment_info(payment, order) |> repo.update()
    end)
    |> Repo.transaction()
  end

  defp apply_inventory_reductions(%{cart: %{items: []}}) do
    {:error, "Cars does not have items"}
  end

  defp apply_inventory_reductions(%{cart: %{items: items}}) do
    items
    |> Enum.reduce(Multi.new(), fn %{quantity: qty, item: item}, multi ->
      multi
      |> Multi.update(
        "item-#{item.id}",
        Item.update_changeset(item, %{quantity: item.quantity - qty})
      )
    end)
  end

  defp save_payment_info(
         %{payment_method: "credit_card", card_number: card_number} = payment_info,
         order
       ) do
    card_number
    |> String.length()
    |> create_payment_struct(payment_info, order)
    |> set_order_fields()
    |> then(&Order.payment_changeset(order, &1))
  end

  defp save_payment_info(_paymet_info, _order),
    do: {:error, "Credit card required for checkout"}

  defp create_payment_struct(16 = _card_lenght, %{card_number: card_number}, %{
         contact_info: %{email: email},
         cart: %{items: items}
       }) do
    %{
      last_four: String.slice(card_number, 12..15),
      email: email,
      amount: Enum.reduce(items, 0.0, &(&1.price + &2))
    }
  end

  defp create_payment_struct(_card_lenght, _payment_info, _order),
    do: {:error, "Please validate card number"}

  defp set_order_fields(payment_attrs) do
    order_fields = %{
      price: payment_attrs.amount,
      status: "confirmed",
      delivery_date: NaiveDateTime.add(NaiveDateTime.utc_now(), 2, :second)
    }

    {order_fields, payment_attrs}
  end
end
```

## Branch
* ecommerce-part1-ecto-stream

Work with streams from Repo.stream

```elixir
# lib/items/items.ex
def get_items_by_stream() do
  {:ok, items} =
    Repo.transaction(fn ->
      Item
      |> Repo.stream()
      |> Stream.map(&format_item/1)
      |> Enum.to_list()
    end)

  items
end

defp format_item(item) do
  %{
    name: item.name,
    description: item.description,
    price: item.price,
    sku: item.sku
  }
end
```

