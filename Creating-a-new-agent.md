Huginn's Agents can create and receive events, and can be scheduled to run code at certain times or intervals.  Creating a new Huginn Agent is not difficult, you simply create a new subclass of Agent which defines a set of required methods.

Agents in the core repository are stored in `app/models/agents`, with RSpec specs in `spec/models/agents`.  General-purpose Agents are welcome there; Agents for a specific service or a narrow use case are better published as gems with [huginn_agent](https://github.com/huginn/huginn_agent), which uses the same API described here.  See [CONTRIBUTING.md](https://github.com/huginn/huginn/blob/master/CONTRIBUTING.md) before sending a pull request.

# Description

Use the `description` class method to set a Markdown description for your agent.  For example:

    description <<~MD
      The WeatherAgent creates an event for the day's weather at a given `location`.

      You must set up an [API key for Pirate Weather](https://pirate-weather.apiable.io/) in order to use this Agent.
    MD

# Options

Agents are configured with a JSON structure from the user, accessible raw via `options` and available with [[Liquid|Formatting Events using Liquid]] interpolation performed in `interpolated`.  You should define a method called `default_options` that returns an example default configuration for your type of Agent.  Additionally, you should define a method called `validate_options` that performs Rails validation on the contents of `options`, if any fields are required.  You generally don't want to look at `interpolated` within `validate_options`.  Here's an example of `default_options`:

    def default_options
      { 'location' => '37.779329,-122.41915' }
    end

    def validate_options
      errors.add(:base, 'location is required') unless options['location'].present?
    end

# Scheduling

Agents can be scheduled to run at certain times, or on certain intervals.  When a schedule is triggered, the `check` method in your Agent will be called.  If your agent should be schedulable, use the `default_schedule` class method to declare a default, otherwise you should call `cannot_be_scheduled!`.  Possible schedules are: `every_1m`, `every_2m`, `every_5m`, `every_10m`, `every_30m`, `every_1h`, `every_2h`, `every_5h`, `every_12h`, `every_1d`, `every_2d`, `every_7d`, `midnight`, `1am`, `2am`, `3am`, `4am`, `5am`, `6am`, `7am`, `8am`, `9am`, `10am`, `11am`, `noon`, `1pm`, `2pm`, `3pm`, `4pm`, `5pm`, `6pm`, `7pm`, `8pm`, `9pm`, `10pm`, `11pm`, and `never`

    default_schedule "8pm"

    def check
      create_event payload: forecast_for(interpolated['location']).merge('location' => interpolated['location'])
    end

If your Agent creates events, as this example from the [WeatherAgent](https://github.com/huginn/huginn/blob/master/app/models/agents/weather_agent.rb) does, then you should use the `event_description` class method to detail what data those events contain.

    event_description <<~MD
      Events look like this:

          {
            "location": "37.779329,-122.41915",
            ...
            "humidity": 0.72,
            "summary": "Clear"
          }
    MD

# Receiving Events

If your Agent can receive events, define a method called `receive` that accepts an array of incoming events.  Otherwise, please annotate it with a call to `cannot_receive_events!`.  Call `no_bulk_receive!` if your Agent should be given one event at a time.

# Creating Events

In code, your Agent can create events with `create_event payload: { ... }`.  If your Agent will never create events, please annotate it with a call to `cannot_create_events!`.

# Memory

Agents have memory that can be used to maintain state between scheduled intervals or received events.  It will be loaded and saved automatically for you and is available in `memory`.

# Logging

Your Agent should create AgentLogs when interesting things happen, especially errors.  Call `log` or `error` with a log message and, optionally, `:outbound_event` or `:inbound_event` to keep track of events tied to the log message.

_Note:_ Attempting to call `log` or `error` from `validate_options` will cause an error, as the log message will attempt to associate itself in the database as a child of the agent, which does not yet exist during creation. Instead, use `errors.add` (see Options header above.)

# Dry runs

Call `can_dry_run!` in your Agent class to let users try it from the Agent editor with the "Dry Run" button.  A dry run calls `check`, or `receive` with a sample event, on a read-only copy of the Agent.  Events and logs are collected instead of saved, and the editor shows them along with the resulting memory.  Check `dry_run?` to skip side effects outside Huginn, such as sending a message, or do not declare `can_dry_run!` at all.

# Is it working?

It's nice to be able to tell the user if their instance of your Agent is working correctly.  You should define a method called `working?` that returns true when everything seems good.  Here's an example for an Agent that primarily creates events and has an `expected_update_period_in_days` option:

    def working?
      event_created_within?(interpolated['expected_update_period_in_days']) && !recent_error_logs?
    end

And here is an example for an Agent that primarily receives events and has an `expected_receive_period_in_days` option:

    def working?
      last_receive_at && last_receive_at > interpolated['expected_receive_period_in_days'].to_i.days.ago && !recent_error_logs?
    end

You can, of course, write Agent-specific code in `working?`.

# UI

Agents can have a custom UI by defining a show view at: `app/views/agents/agent_views/<agent name>/_show.html.erb`.  If they need to have server-side functionality, you may POST data to the `handle_details_post_agent_path` and handle it with `handle_details_post` in your Agent.  See the [ManualEventAgent](https://github.com/huginn/huginn/blob/master/app/models/agents/manual_event_agent.rb) and its [details view](https://github.com/huginn/huginn/blob/master/app/views/agents/agent_views/manual_event_agent/_show.html.erb) for an example.

# Receiving Web Requests

Your Agent can receive web requests by implementing `receive_web_request`.  The URL for your Agent will be something like `http://yourserver.com/users/:user_id/web_requests/:agent_id/:secret` where `:user_id` is a User's id, `:agent_id` is an Agent's id, and `:secret` is a token that should be user-specifiable in your Agent's configuration and checked by `receive_web_request`. It is highly recommended that every Agent verify this token whenever `receive_web_request` is called. For example, one of your Agent's options could be `secret` and you could compare this value to `params[:secret]` whenever `receive_web_request` is called on your Agent, rejecting invalid requests.

Your Agent's `receive_web_request` method should return an Array containing a response, a status code, and optionally a MIME type and a Hash of response headers.  For example:

    [{ status: "success" }, 200]

or

    ["not found", 404, 'text/plain']

Here is an example implementation of `receive_web_request`:

```ruby
def receive_web_request(params, method, format)
  secret = params.delete('secret')
  return ["Please use POST requests only", 401] unless method == "post"
  return ["Not Authorized", 401] unless secret == interpolated['secret']

  # do something with params here

  ['Done!', 200, 'text/plain']
end
```

If you need more parameters from the request object, you can also define `receive_web_request` like this:

```
def receive_web_request(request)
end
```

Please see the [WebRequestsController](https://github.com/huginn/huginn/blob/master/app/controllers/web_requests_controller.rb) for more documentation, as well as the implementations of `receive_web_request` in [WebhookAgent](https://github.com/huginn/huginn/blob/master/app/models/agents/webhook_agent.rb) and [DataOutputAgent](https://github.com/huginn/huginn/blob/master/app/models/agents/data_output_agent.rb).

# Specs

Add specs for your Agent in `spec/models/agents/<agent name>_spec.rb`, and run them with `bundle exec rspec spec/models/agents/<agent name>_spec.rb`.  Existing Agent specs show how to stub HTTP requests and check the events an Agent creates.
