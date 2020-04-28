Adding additional formats is simple. 

New formats can be added by adding the format to the format directory, no core changes are required

To get started:
* Create a file in the format directory, named `[format name].py`
* The class name must be `format_[format name]`
* The minimum functions are 
  - `__init__` expecting `config` and `output_config`
    - config is the overall application configuration
    - output_config is configuration related to the output
  - `generate` expecting `events` and `feed_name`
    - events is a python list of events
    - feed_name is the name of the feed
