# Ruby on Rails #

## links
- [データ型一覧＆DB対応表](http://kosuke-komiya.info/wiki/index.php?RubyOnRails_Types)
- 永続化しないモデルの作り方 [Rails3 ActiveRecordではないモデル](http://tsubo3.wordpress.com/2011/12/26/rails3-activerecord%E3%81%A7%E3%81%AF%E3%81%AA%E3%81%84%E3%83%A2%E3%83%87%E3%83%AB/)

## Memo
- テーブル名の複数形をなくす場合
```
ActiveRecord::Base.pluralize_table_names = false
```

## Handled Exceptions
<table>
<tr><th>Status Code<th>Exception<th>Reason
<tr><td>404 NotFound<td>ActionController::RoutingError<td>routes.rbが解決できなかった
<tr><td>404 NotFound<td>AbstractController::ActionNotFound<td>routes.rbで指定されたActionが見つからなかった
<tr><td>405 Method Not Allowed<td>ActionController::MethodNotFound<td>不明
<tr><td>501 Not Implemented<td>ActionController::NotImplemented<td>不明、直接この例外を投げるべきか？
<tr><td>406 Not Acceptable<td>ActionController::UnknownFormat<td>HTMLを返すActionにJSONを要求したなど
<tr><td>422 Unprocessable Entity<td>ActionController::InvalidAuthenticityToken<td>
<tr><td>400 Bad Request<td>ActionController::BadRequest<td>不明
<tr><td>404 NotFound<td>ActiveRecord::RecordNotFound<td>find(id)で見つからなかった場合
<tr><td>409 Conflict<td>ActiveRecord::StaleObjectError<td>楽観ロックで競合した場合
<tr><td>422 Unprocessable Entity<td>ActiveRecord::RecordInvalid<td>設定したvalidationに失敗したとき。
<tr><td>422 Unprocessable Entity<td>ActiveRecord::RecordNotSaved<td>不明（validationで失敗したときらしいが）
</table>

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