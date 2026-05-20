Migrations are how we make changes to our translations.

i18n-migrations makes it easy to add new ones. 

Let's imagine we are adding a dialog to sort companies.

## 1. Create a new migration file

```bash
$ i18n-migrate new add_sort_dialog
```

This will generate a migration file in your `i18n/migrate` directory.

### 2. Add your changes to the migration

Open up the new file and add your changes. Use the methods `add`, `rm`, `mv`, `update`.

Your file might look something like this:

```ruby
require 'i18n-migrations'

class AddReorderDialog202007270935 < I18n::Migrations::Migration
  def change
    add('nav.reorder', 'Re-order')
    add('companies.reorder.instructions', 'Drag companies to reorder them')

    # this needs to be shared between pages
    mv('other_page.save', 'actions.save')
    
    # updating text for no_companies message - key, new value, old value
    update('companies.no_companies', 'There are no companies yet', 'No companies')
  end
end
```

## 3. Play the migration locally

Playing the migration on your system allows you to continue development, and test / tweak the migration

```bash
$ i18n-migrate migrate
```

If you need to, you can rollback the migration

```bash
$ i18n-migrate rollback
```

Then make changes to the migration and play it again

## 4. Push the migration

Whether you are using CrowdTranslate or Google Spreadsheets, 

```base
$ i18n-migrate push
```

This will run any missing migrations, and pull all updated locale files from the remote version. You are now good to checkin your code and push to prod.

