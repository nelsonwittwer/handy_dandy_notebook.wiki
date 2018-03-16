# Config
If you'd like to check how configs are set for Rails or gems that employ a railtie, bust open a console and use something like this:

```ruby
Rails.application.config.elastic_apm

=> {:server_url=>"http://localhost:8200", :secret_token=>nil, :service_name=>nil, :service_version=>nil, :environment=>"production", :enabled_environments=>["production"], :framework_name=>nil, :framework_version=>nil, :hostname=>nil, :log_path=>"-", :log_level=>1, :logger=>nil, :max_queue_size=>500, :flush_interval=>10, :transaction_sample_rate=>1.0, :transaction_max_spans=>500, :filter_exception_types=>[], :http_timeout=>10, :http_open_timeout=>10, :debug_transactions=>false, :debug_http=>false, :verify_server_cert=>true, :source_lines_error_app_frames=>5, :source_lines_span_app_frames=>5, :source_lines_error_library_frames=>0, :source_lines_span_library_frames=>0, :enabled_injectors=>["net_http"], :current_user_id_method=>:id, :current_user_email_method=>:email, :current_user_username_method=>:username, :view_paths=>[], :root_path=>"/app"}
```