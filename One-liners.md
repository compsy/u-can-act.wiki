Welcome to the vsv wiki!

### Create test user on staging?
``` ruby
  prot_sub = Student.first.protocol_subscriptions.create(
    protocol: Protocol.find_by_name('pilot - studenten 2x per week'),
    state: ProtocolSubscription::ACTIVE_STATE,
    start_date: Time.zone.now.beginning_of_week
  )
  responseobj = prot_sub.responses.second
  responseobj.update_attributes!(
    open_from: Time.new(2017,06,26),
    invited_state: Response::SENT_STATE)
  responseobj.initialize_invitation_token!
```