# Branch
* ecommerce-testing-begin

# Faker
* [Faker](https://github.com/elixirs/faker)

Faker is Elixir library for generating fake data.

## Installation

```elixir
# mix.exs
defp deps do
  [ 
    {:faker, "~> 0.17", only: :test},
  ]
end

# test/test_helpers.exs
ExUnit.start()
Faker.start()
Ecto.Adapters.SQL.Sandbox.mode(EcommerceCourse.Repo, :manual)
```

# ExMachina
* [ExMachina](https://github.com/thoughtbot/ex_machina)

ExMachina makes it easy to create test data and associations. It works great with Ecto, but is configurable to work with any persistence library.

## Installation

```elixir
# mix.exs
defp deps do
  [
    {:ex_machina, "~> 2.7.0", only: :test},
  ]
end

# test/test_helpers.exs
Faker.start()
ExUnit.start()
Ecto.Adapters.SQL.Sandbox.mode(EcommerceCourse.Repo, :manual)
{:ok, _} = Application.ensure_all_started(:ex_machina)
```

## Factories

Create main Factory file for manage entities

```elixir
# test/support/factory.ex
defmodule EcommerceCourse.Factory do
  use ExMachina.Ecto, repo: EcommerceCourse.Repo
end
```

Create factories for generate data in separate files

```elixir
defmodule EcommerceCourse.UserFactory do
  alias EcommerceCourse.Users.User

  defmacro __using__(_opts) do
    quote do
      def user_factory do
        date = NaiveDateTime.utc_now() |> NaiveDateTime.truncate(:second)

        %User{
          last_logged_in: date,
          email: Faker.Internet.email(),
          password: Faker.String.base64(),
          username: Faker.Internet.user_name()
        }
      end
    end
  end
end
```

For use the factory created we need to add the struct factory to main factory faile

```elixir
# test/support/factory.ex
defmodule EcommerceCourse.Factory do
  use ExMachina.Ecto, repo: EcommerceCourse.Repo
  use EcommerceCourse.UserFactory
end
```

We need to import the factory in the tests that we want to use it

```elixir
defmodule EcommerceCourse.UsersTest do
  import EcommerceCourse.Factory
end
```

## Using

At this time you could insert data or create new struct of User by ex_machina behaviours

```elixir
test "return one user in list" do
  user = insert(:user)
  [first_user] = Users.list_users()

  assert user == first_user
end
```

Type `insert(:user)` for insert only one user on the context of the test

```elixir
test "return a list of users" do
  insert_list(5, :user)
  users = Users.list_users()

  assert length(users) == 5
end
```

Type `insert_list(5, :user)` for insert a list of 5 users on the context of the test

Or we can change params of the inserted entity as keyword list to control the results or some tests validations

```elixir
test "sample insert user" do
  insert(:user, username: "test")
end
```

In other hand if we don't want to save the entity on database we could only build the struct of the entity without saving it

```elixir
test "sample build user" do
  build(:user)
end
```

# Mock
* [Mock](https://github.com/jjh42/mock)

A mocking library for the Elixir language.

## Installation

```elixir
# mix.exs
defp deps do
  [ 
    {:mock, "~> 0.3.0", only: :test},
  ]
end
```

## Using

For use `mock` we need to import on the tests that we want to use it

```elixir
defmodule EcommerceCourse.OrdersTest do
  import Mock
end
```

We could mock a response from the module that we don't want to test in the current test

For example for this function

```elixir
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

If we don't want to test the checkout module since we will have other test for validate it, we could mock it.

```elixir
describe "create_order/2" do
  test "with valid params" do
    with_mock(Checkout,
      submit_order: fn _order, _payment_info -> {:ok, %{status: "confirmed"}} end
    ) do
      contact_info = insert(:contact_info)
      user = insert(:user)
      cart = insert(:cart)

      order =
        Orders.create_order(
          %{
            "location" => Faker.Address.street_name(),
            "contact_info_id" => contact_info.id,
            "user_id" => user.id,
            "cart_id" => cart.id
          },
          %{}
        )

      assert {:ok, %{status: "confirmed"}} == order
    end
  end
end
```

Of course we could combine our tests dependencies.

# Mimic
* [Mimic](https://github.com/edgurgel/mimic)
A mocking library for the Elixir language.

## Installation

```elixir
# mix.exs
defp deps do
  [ 
    {:mimic, "~> 1.7", only: :test}
  ]
end
```

## Using

Modules need to be prepared so that they can be used.

```elixir
# test/test_helpers.exs
alias EcommerceCourse.Items.BulkUpload
Mimic.copy(BulkUpload)
```

Calling `copy` will not change the behaviour of the module.

For use in test we could use it like this:

```elixir
defmodule EcommerceCourse.Items.BulkUploadTest do
  use ExUnit.Case
  use Mimic

  alias EcommerceCourse.Items.BulkUpload

  describe "bulk_upload/1" do
    test "bulk_upload with fake result" do
      BulkUpload
      |> stub(:bulk_upload, fn _file_path -> :stub end)
      |> expect(:bulk_upload, fn _file_path -> {:ok, "File processed"} end)

      assert BulkUpload.bulk_upload("Valid path")
    end
  end
end
```

### Stub

`stub/1` will change every module function to throw an exception if called.

### Expect

`expect/4` changes a specific function and it works like a queue of operations. It has precedence over stubs and if not called a verification error will be thrown.

### Reject

One may want to reject calls to a specific function. `reject/1` can be used to achieved this behaviour.