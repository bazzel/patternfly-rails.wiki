```
$ bin/rails generate scaffold movie title:string year:integer plot_summary:string{500} 'gross_takings:decimal{5,2}' available_on_dvd:boolean
```

```
# app/model/movie.rb
class Movie < ApplicationRecord
  validates :title, :year, presence: true
end
```

```
$ bin/rails db:migrate
```

...