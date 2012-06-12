# Ruby on Rails #

## Memo
- テーブル名の複数形をなくす場合
```
ActiveRecord::Base.pluralize_table_names = false
```

## Rails Generators ##

[Creating and Customizing Rails Generators & Templates](http://guides.rubyonrails.org/generators.html)

同じ ``ModelGenerator`` クラスであっても、 [``ActiveRecord::Generators::ModelGenerator``](https://github.com/rails/rails/blob/master/activerecord/lib/rails/generators/active_record/model/model_generator.rb) と [``Rails::Generators::ModelGenerator``](https://github.com/rails/rails/blob/master/railties/lib/rails/generators/rails/model/model_generator.rb) の二種類があることに注意。

継承

- [``Rails::Generators::NamedBase``](https://github.com/rails/rails/blob/master/railties/lib/rails/generators/named_base.rb)
> [``ActiveRecord::Generators::Base``](https://github.com/rails/rails/blob/master/activerecord/lib/rails/generators/active_record.rb)
> [``ActiveRecord::Generators::MigrationGenerator``](https://github.com/rails/rails/blob/master/activerecord/lib/rails/generators/active_record/migration/migration_generator.rb)
- [``Rails::Generators::NamedBase``](https://github.com/rails/rails/blob/master/railties/lib/rails/generators/named_base.rb)
> [``Rails::Generators::MigrationGenerator``](https://github.com/rails/rails/blob/master/railties/lib/rails/generators/rails/migration/migration_generator.rb)

## ActiveRecord - Association ##

```Ruby
def belongs_to(name, options = {})
  Builder::BelongsTo.build(self, name, options)
end
```

```Ruby
class ActiveRecord::Associations::Builder::Association
  def self.build(model, name, options)
    new(model, name, options).build
  end
  def initialize(model, name, options)
    @model, @name, @options = model, name, options
  end
  def build
    validate_options
    reflection = model.create_reflection(self.class.macro, name, options, model)
    define_accessors
    reflection
  end
```