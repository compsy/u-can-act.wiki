Welcome to the vsv wiki!

### Create test user on staging?
``` ruby
  stud = Student.create(first_name: 'Name',
                   last_name: 'Lastname',
                   mobile_phone: 'phonenumber')

  prot_sub = stud.protocol_subscriptions.create(
    protocol: Protocol.find_by_name('pilot - studenten 2x per week'),
    state: ProtocolSubscription::ACTIVE_STATE,
    start_date: Time.zone.now.beginning_of_week
  )
  
  # second because we want thursday questionnaire
  responseobj = prot_sub.responses.second
  
  prot_sub.responses.select{|x| x.id != responseobj.id}.each{|x| x.destroy!}
  
  responseobj.update_attributes!(
    open_from: 4.weeks.from_now.in_time_zone,
    invited_state: Response::SENT_STATE)
  responseobj.initialize_invitation_token!
  responseobj.invitation_token.token
```