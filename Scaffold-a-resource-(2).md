```
$ bin/rails generate scaffold movie title:string year:integer plot_summary:string{500} 'gross_takings:decimal{5,2}' available_on_dvd:boolean
```

```
# app/model/movie.rb
class Movie < ApplicationRecord
  validates :title, presence: true
  validates :year, presence: true
  validates :plot_summary, length: { maximum: 500 }
end
```

```
$ bin/rails db:migrate
```
```
# app/views/movies/index.html.erb
<h1>Movies</h1>
<%= pf_flash %>
<table class="table table-striped table-bordered">
  ...
        <td><%= number_to_currency movie.gross_takings %></td>
  ...
</table>
...

# app/views/movies/show.html.erb
<%= pf_flash %>
...

# app/views/movies/edit.html.erb
<h1><%= @movie.title_was %></h1>
```

```
# db/seeds.db
require 'csv'

filename = Rails.root.join('db/movies.csv')

Movie.destroy_all

CSV.foreach(filename, col_sep: ';', headers: true) do |row|
  Movie.create row.to_h
end
```
```
$ bin/rails db:seed
```
