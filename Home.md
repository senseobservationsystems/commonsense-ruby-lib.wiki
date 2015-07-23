Welcome to the commonsense-ruby-lib wiki!

## sample usage

run the cs console with 

    $ cs console

```ruby

# create new client
cl = CS::Client.new;
cl.login('knowledge@sense-os.nl', 'Test12345')
cl.logger = Logger.new STDOUT, level: Logger::INFO

# another client, this credentials are stored in ~/.cs.yml (Refer to Readme)
ahmy = new_client 'ahmy_sf'

# listing sensor
ahmy.sensors

# avaliable parameters
ahmy.sensors.parameters

# querying sensor
ahmy.sensors.count # number of sensors
ahmy.sensors.where(owned: true) # return sensors that owned by user ahmy
ahmy.sensors.where(owned: false) # return sensors that is shared to user ahmy

# creating sensor
sensor = cl.sensors.build # build the sensor object 
sensor.name = 'test'

# save,  should fail
sensor.save # return true/false
sensor.save! # throw exception if failed (ex: no data_type)

# creating sensor and store it
sensor = cl.sensors.build
sensor.name = 'test'
sensor.device_type = 'foo'
sensor.data_type = 'int'
sensor.save!

# ahmy's last sensor
ahmy.sensors.last

# show available parameters while querying the sensor data
sensor.data.parameters

# find sensor by id
ahmy.sensors.find(421408)

# find by name
ahmy.sensors.find_by_name(/time_active/)
ahmy.sensors.find_by_name(/time_active/, owned: false) # not belong to ahmy

# get first sensor with the name containing time_active
ahmy_sensor = ahmy.sensors.find_by_name(/time_active/).first

# show available parameters while querying sensors
sensor.data.parameters

# querying with ruby date object
ahmy_sensor.data.where(start_date: Time.new(2014,1,1), end_date: Time.new(2014,1,2))

# time-lord
# gem install time-lord
# it will add function to the number object

1.day
# => 86400
1.weeks
# => 604800
1.week
# => 604800

1.day.ago # will return range from 1 day ago to now 
1.day.from_now # will return range from now to 1 day in the future

# querying data with time-lord
sensor.data.where(start_date: 1.month.ago)
sensor.data.from(1.month.ago).to(1.week.ago)

# add data
data = sensor.data.build;
data.date = Time.now;
data.value = 1;
data.save!

# more compact version
sensor.data.build(date: Time.now, value: 1).save!

# check data
sensor.data
sensor.data.where(sort:"ASC")
sensor.data.where(sort:"DESC")

sensor.data.where(interval: 1.minute)

sensor.data.first
sensor.data.last

sensor.data.each {|x| puts "date #{x.date}, value #{x.value}"}

# delete
sensor.data.each {|x| x.delete! }
sensor.data.each(&:delete)

sensor.data
sensor.data.count

# collection
k1_sensor = cl.sensors.build(name:'k1', device_type:'k', data_type:'int');
k1_sensor.save!

# fill in some data for k1
for i in (10).downto(0)
  k1_sensor.data.build(time: (i * 30).minute.ago, value: i).save!
end

collection = k1_sensor.data.collection
for i in (1000).downto(0)
  collection.push k1_sensor.data.build(date: (i * 30).minute.ago, value: i)
end
collection.save!

k2_sensor = cl.sensors.build(name:'k2', device_type:'k', data_type:'int');
k2_sensor.save!

# copying sensor data
ahmy_sensor = ahmy.sensors.find_by_name(/position/).first

k3_sensor = cl.sensors.build(name:'k3', device_type:'k', data_type:'int');
k3_sensor.save!

k3_sensor.copy_data(ahmy_sensor)
```