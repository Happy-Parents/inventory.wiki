# Configurable table columns

Every admin can choose which columns they see in an ActiveAdmin index table.
The choice is saved per admin in the `admin_table_preferences` table, so it
follows them to any browser they sign in from.

## Where the pieces live

| | |
|---|---|
| Library | `lib/configurable_columns/` (+ `config/initializers/configurable_columns.rb`) |
| Storage | `AdminTablePreference` / `admin_table_preferences` |
| Picker UI | `app/views/admin/table_columns/` |
| Settings page | `app/admin/table_columns.rb` → **Налаштунки → Колонки таблиць** |

The library sits in `lib/` and is **excluded from the autoload paths**
(`config/application.rb`), because its modules are mixed into ActiveAdmin
classes that are never reloaded — a reloadable module in that position breaks
in development. The initializer `require`s it explicitly.

Nothing here needs a migration or new assets — the table and the views already
exist. Converting a resource is a change to one file in `app/admin/`.

---

## Step 1 — move the index columns into a declaration

Take the `column` lines out of the `index do … end` block and put them in a
`configurable_columns do … end` block at the top level of the registration.
The lines themselves do not change.

Say the new model is `Supplier`, registered in `app/admin/suppliers.rb`:

```ruby
# before
ActiveAdmin.register Supplier do
  index do
    selectable_column

    column :name
    column :country
    column(:orders_count) { |supplier| supplier.orders.size }
    column :notes
    actions
  end
end
```

```ruby
# after
ActiveAdmin.register Supplier do
  configurable_columns do
    column :name
    column :country
    column(:orders_count) { |supplier| supplier.orders.size }
    column :notes, default: false
  end

  index do
    selectable_column
    configurable_columns
    actions
  end
end
```

Two things happened: the declaration lists everything an admin *may* see, and
`index` now renders whatever that admin actually chose.

### What `column` accepts

| Option | Meaning |
|---|---|
| first argument | the **key** — identifies the column in the database and in the form. Keep it stable; renaming it resets every admin's choice for that column. |
| `default:` | `true` (default) shows the column to an admin who has never opened the picker; `false` keeps it hidden until they tick it. |
| `label:` | overrides the header text. Prefer a translation (step 2) and leave this out. |
| a block | the cell contents, exactly as in a normal `index` block. |
| anything else | passed straight to ActiveAdmin — `sortable:`, `class:`, and so on. |

```ruby
configurable_columns do
  column :name                                                    # plain attribute
  column :notes, default: false                                   # opt-in column
  column :sku, label: 'SKU'                                       # literal header
  column(:qty, sortable: 'stock_items_quantity') { |s| s.total }  # computed + sortable
end
```

`selectable_column` and `actions` stay outside the declaration on purpose:
batch actions depend on the checkbox column, and the row actions should never
be hideable.

## Step 2 — add the translations

Header text and the checkbox labels both come from
`human_attribute_name`, so a column called `:country` needs a key under the
model in `config/locales/activerecord.uk.yml`:

```yaml
uk:
  activerecord:
    attributes:
      supplier:
        name: "Назва"
        country: "Країна"
        orders_count: "К-сть замовлень"
        notes: "Нотатки"
```

A key that is not a real database column (`orders_count` above) works the same
way — it is just a translation lookup. Without a translation the label falls
back to a humanized version of the key ("Orders count"), which is the usual
sign that this step was skipped.

## Step 3 — check it

```bash
bin/dev                       # or docker compose up
```

Open the resource's index page. You should see:

- the table rendering the `default: true` columns, in declaration order;
- a **Колонки** section in the right sidebar, under the filters, with one
  checkbox per declared column and a **Зберегти колонки** button;
- the table listed on **Налаштунки → Колонки таблиць** together with every
  other converted table.

Tick a few boxes, save, and confirm the table changes and survives a reload.
Sign in as a second admin to confirm their table is untouched.

## Step 4 — cover it with a spec (optional but cheap)

The library has its own full test suite (see **Tests** below), so a converted
resource does not need to re-test the mechanism. One request spec asserting
that a saved selection is honoured is enough:

```ruby
it 'renders only the columns the admin saved' do
  AdminTablePreference.store(admin: admin, resource_key: 'suppliers', keys: %i[name])

  get admin_suppliers_path

  expect(response.body.scan(/data-column="([^"]+)"/).flatten).not_to include('country')
end
```

The `resource_key` is the plural route key of the resource — `suppliers`,
`stock_items` — the same string that appears in the form and in the database.

```bash
bundle exec rspec
bin/rubocop
```

---

## Reference

### Where admins change it

* the **Колонки** sidebar on the index page itself;
* **Налаштунки → Колонки таблиць** (`/admin/table_columns`), which shows the
  same form for every configurable table at once.

Both post to `PATCH /admin/table_columns/update`. That action always writes for
`current_active_admin_user` — the admin id never comes from the request — and
intersects the submitted keys with the declared ones, so the stored list can
only ever contain keys the code declares.

### Storage seam

The library never names the storage model directly. It reads through
`ConfigurableColumns.preference_store`, which defaults to `AdminTablePreference`
and accepts any object answering:

```ruby
visible_column_keys(admin, resource_key) # => [Symbol] | nil   (nil = never saved)
```

Assigning `nil` restores the default. That is what lets the library be specced
without a database.

### Column blocks and `self`

ActiveAdmin invokes a column block with a bare `block.call(resource)`, so the
block keeps whatever `self` it was written under. Written inside a
`configurable_columns` block that is the declaration builder, which knows no
view helpers, so the library rebinds the block to the rendering table. That is
why `column(:product) { |si| product_name_and_sku(si.product) }` works exactly
as it did inside a plain `index` block — if it ever stops working, that
rebinding in `lib/configurable_columns/column.rb` is the place to look.

### Tests

The library is covered on its own terms, not through any application table:

| File | Covers |
|---|---|
| `spec/lib/configurable_columns_spec.rb` | the module: store seam, `visible_columns`, `resources`, `resource_for`, `NotDeclared` |
| `spec/lib/configurable_columns/column_spec.rb` | argument shapes emitted to ActiveAdmin, block rebinding, labels |
| `spec/lib/configurable_columns/registry_spec.rb` | declaration order, defaults, selection and fallback rules |
| `spec/lib/configurable_columns/dsl_spec.rb` | registry assignment and the sidebar section it adds |
| `spec/lib/configurable_columns/resource_extension_spec.rb` | the accessor on the ActiveAdmin resource |
| `spec/lib/configurable_columns/table_renderer_spec.rb` | what the index table actually emits per admin |
| `spec/requests/admin/table_columns_spec.rb` | the whole feature against real ActiveAdmin |

Unit specs use the fakes in `spec/support/configurable_columns_fakes.rb` — no
database, no ActiveAdmin. The request spec runs against
`ConfigurableColumnsDummy`, a throwaway model, table and ActiveAdmin
registration created in `spec/support/configurable_columns_dummy.rb` for the
test environment only, so converting or deleting application resources can
never break the library's tests.

Line and branch coverage of `lib/configurable_columns/` is 100%; verify with
Ruby's built-in `Coverage` if you change the library.

---

## Rules worth knowing

- **Column order is the code's, not the admin's.** Checking boxes changes what
  is shown, never the order; the order is always the declaration order.
- **A table can never be empty.** If an admin unticks everything, the declared
  defaults come back.
- **Deleting a column from `app/admin` is safe.** Keys that are no longer
  declared are dropped both when reading and when saving — no migration, no
  error.
- **Adding a column is not retroactive.** An admin who has already saved a
  selection for that table keeps exactly what they picked, so a newly added
  `default: true` column will *not* appear for them until they open the picker
  and tick it. Announce new columns, or ask them to press **Зберегти колонки**
  once. (This is a known rough edge; the storage format is planned to change
  to a "hidden/shown" delta, which fixes it.)
- **CSV export is unaffected.** The download still follows the `csv` block of
  the resource, not the admin's selection.
- **Sorting is unaffected.** Sorting happens in the controller from the URL, so
  hiding the column that is currently sorted on breaks nothing.
- **Permissions are respected.** The settings page only lists tables the
  current admin is allowed to read — a manager does not see the Admins table
  there.

## Troubleshooting

| Symptom | Cause |
|---|---|
| `ConfigurableColumns::NotDeclared` on the index page | `index` calls `configurable_columns` but the registration has no `configurable_columns do … end` block. |
| Table renders, but no **Колонки** sidebar | The declaration block is missing — the sidebar is created by it. Check it is at the top level of `ActiveAdmin.register`, not inside `index`. |
| The table is not listed on the settings page | Same cause, or the current admin is not authorized to read that resource. |
| Labels show English like "Orders count" | Missing `activerecord.attributes.<model>` translation (step 2). |
| `NoMethodError` for a view helper inside a column block | The block is not being rebound to the table — see **Column blocks and `self`**. |
| A column cannot be unticked | It is `selectable_column` or `actions` — those are intentionally not configurable. |
