# Configurable table columns

Every admin can choose which columns they see in an ActiveAdmin index table.
The choice is saved per admin in the `admin_table_preferences` table, so it
follows them to any browser they sign in from.

This page is the recipe for switching a **new resource** over to it. For how
the mechanism works internally, see `docs/table_columns.md` in the application
repository.

## Where the pieces live

| | |
|---|---|
| Engine | `lib/configurable_columns/` (+ `config/initializers/configurable_columns.rb`) |
| Storage | `AdminTablePreference` / `admin_table_preferences` |
| Picker UI | `app/views/admin/table_columns/` |
| Settings page | `app/admin/table_columns.rb` → **Налаштунки → Колонки таблиць** |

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

`spec/requests/admin/table_columns_spec.rb` already tests the mechanism
end-to-end against Products, so a new resource does not need the same depth.
One request spec asserting that a saved selection is honoured is enough:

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

## Rules worth knowing

- **Column order is the code's, not the admin's.** Checking boxes changes what
  is shown, never the order; the order is always the declaration order.
- **A table can never be empty.** If an admin unticks everything, the declared
  defaults come back.
- **Deleting a column from `app/admin` is safe.** Saved keys that no longer
  exist are ignored — no migration, no error.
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
| A column cannot be unticked | It is `selectable_column` or `actions` — those are intentionally not configurable. |
