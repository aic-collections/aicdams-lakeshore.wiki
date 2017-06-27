

For migrating Authority references:

```bash
RAILS_ENV=production bundle exec rake authorities:migrate
RAILS_ENV=production bundle exec rake lakeshore:load_lists
```
The first command will alter the model type (:hasModel) of existing authorities.  The second command will then load the lists as expected.  

NB: Running the second command first, which was once the process, will fail with `ActiveFedora::IllegalOperation: Attempting to recreate existing ldp_source` unless the model has changed.