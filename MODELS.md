## DB 

##SIMPLE DUMP TO ONE TABLE
class Racedaydump(db.Model):
    __tablename__ = "racedaydump"
    id = Column(BigInteger, primary_key = True, autoincrement = True, nullable = False) 
    racedate = Column(db.Date, nullable=False)
    racecoursecode = db.Column(db.String(2))
    runners_list = db.Column(postgresql.ARRAY(String(5)))
    racenumber = db.Column(db.Integer)
    racename = db.Column(db.String(150))
    raceclass = db.Column(db.String(50))
    racerating = db.Column(db.String(50))
    racegoing = db.Column(db.String(10)) #GF GY Y 
    racesurface = db.Column(db.String(15)) #AWT or B+3
    racedistance = db.Column(Integer) # 1000
    utcracetime = db.Column(db.TIMESTAMP()) #exact jump time updatable
    norunners = db.Column(db.Integer)
    horsenumber = db.Column(db.Integer)
    sirename = Column(String(255))
    damname = Column(String(255))
    damsirename = Column(String(255))
    importtype= Column( String(10))
    todaysrating = db.Column(db.Integer)
    lastwonat= db.Column(db.Integer)
    isMaiden = db.Column(db.Boolean)
    seasonstakes =db.Column(db.Float)
    draw = db.Column(db.Integer)
    isScratched = db.Column(db.Boolean)
    priority = db.Column(db.String(100))
    gear = db.Column(db.String(20))
    scmp_runner_comment = db.Column(db.String(256))
    barriertimes = db.Column(postgresql.ARRAY(String(100)))
    jumptimes = db.Column(postgresql.ARRAY(String(100)))
    totalbarrier = db.Column(postgresql.ARRAY(Integer)) 
    totalcanter =db.Column(postgresql.ARRAY(Integer)) 
    totaljump = db.Column(postgresql.ARRAY(Integer)) 
    totalswim = db.Column(postgresql.ARRAY(Integer)) 
    horsename = db.Column(String(255), nullable=False)
    horsecode = db.Column(String(6), nullable=False)
    jockeyname = db.Column(String(255), nullable=False)
    jockeycode = db.Column(String(6), nullable=False)
    trainername = db.Column(String(255), nullable=False)
    trainercode = db.Column(String(6), nullable=False)
    ownername = db.Column(String(255), nullable=False, unique=True)
    
    def __init__(self, racedate, racecoursecode, runners_list, racenumber, racename, raceclass, racerating, racegoing, racesurface, racedistance, 
        utcracetime, norunners, horsenumber, sirename, damname, siredamname, importtype, todaysrating, lastwonat, isMaiden, seasonstakes, draw, priority, gear,scmp_runner_comment, barriertimes, 
        jumptimes,totalbarrier, totalcanter, totaljump, totalswim, horsename, jockeyname, jockeycode, trainername, trainercode, ownername, isScratched=False,):
        self.racedate= racedate
        self.racecoursecode=racecoursecode
        self.runners_list=runners_list
        self.racenumber = racenumber
        self.racename = racename
        self.raceclass = raceclass
        self.racerating = racerating
        self.racegoing = racegoing
        self.racesurface = racesurface
        self.racedistance = racedistance
        self.utcracetime = utcracetime
        self.norunners = norunners
        self.horsenumber = horsenumber
        self.sirename = sirename
        self.damname = damname
        self.siredamname= siredamname
        self.importtype = importtype
        self.todaysrating = todaysrating
        self.lastwonat= lastwonat
        self.isMaiden = isMaiden
        self.seasonstakes = seasonstakes
        self.draw= draw
        self.isScratched = isScratched
        self.priority = priority
        self.gear = gear
        self.scmp_runner_comment = scmp_runner_comment
        self.barriertimes = barriertimes
        self.jumptimes = jumptimes
        self.totalbarrier = totalbarrier
        self.totalcanter = totalcanter
        self.totaljump = totaljump
        self.totalswim =totalswim 
        self.horsename = horsename
        self.horsecode = horsecode
        self.jockeyname = jockeyname
        self.jockeycode = jockeycode
        self.trainername = trainername
        self.trainercode = trainercode
        self.ownername = ownername

##DUMP TO SEVERAL TABLES

##RACEDAY TABLES
class Owner(db.Model):
    __tablename__ = "owner"
    id = Column(BigInteger, primary_key = True, autoincrement = True, nullable = False) 
    name = Column("name", String(255), nullable=False, unique=True)
    __table_args__ = (UniqueConstraint('name'),)
    def __init__(self, ownername):
        self.name= ownername
  
class Horse(db.Model):
    __tablename__ = "horse"
    id = Column(BigInteger, primary_key = True, autoincrement = True, nullable = False) 
    name = Column("horsename", String(255), nullable=False)
    code = Column("horsecode", String(6), nullable=False, unique=True)
    __table_args__ = (UniqueConstraint('horsecode'),)
    def __init__(self, horsename, horsecode):
        self.horsename= horsename
        self.horsecode = horsecode

class Trainer(db.Model):
    __tablename__ = "trainer"
    id = Column(BigInteger, primary_key = True, autoincrement = True, nullable = False) 
    name = Column("trainername", String(255), nullable=False)
    code = Column("trainercode", String(6), nullable=False, unique=True)
    __table_args__ = (UniqueConstraint('trainercode'),)
    def __init__(self, trainername, trainercode):
        self.name= trainername
        self.code = trainercode

class Jockey(db.Model):
    __tablename__ = "jockey"
    id = Column(BigInteger, primary_key = True, autoincrement = True, nullable = False) 
    name = Column("jockeyname", String(255), nullable=False)
    code = Column("jockeycode", String(6), nullable=False, unique=True)
    __table_args__ = (UniqueConstraint('jockeycode'),)
    def __init__(self, jockeyname, jockeycode):
        self.name= jockeyname
        self.code = jockeycode


class Raceday(db.Model):
    __tablename__ = "raceday"
    id = Column(BigInteger, primary_key = True, autoincrement = True, nullable = False) 
    racedate = Column(db.Date, nullable=False)
    racecoursecode = db.Column(db.String(2))
    runners_list = db.Column(postgresql.ARRAY(String(5))) #skips race

    __table_args__ = (UniqueConstraint('racedate', 'racecoursecode'),)
    def __init__(self, racedate, racecoursecode, runners_list):
        self.racedate= racedate
        self.racecoursecode = racecoursecode
        self.runners_list = runners_list

class Race(db.Model):
    __tablename__ = "race"
    id = Column(BigInteger, primary_key = True, autoincrement = True, nullable = False) 
    racenumber = db.Column(db.Integer)
    racename = db.Column(db.String(150))
    raceclass = db.Column(db.String(50))
    racerating = db.Column(db.String(50))
    racegoing = db.Column(db.String(10)) #GF GY Y 
    racesurface = db.Column(db.String(15)) #AWT or B+3
    racedistance = db.Column(Integer) # 1000
    utcracetime = db.Column(db.TIMESTAMP()) #exact jump time updatable
    marketorder = db.Column(db.String(15))
    result = db.Column(db.String(15))
    winodds = db.Column(db.Float)
    favpos = db.Column(db.Integer)
    favodds = db.Column(db.Float)
    norunners = db.Column(db.Integer)
    f4 = db.Column(postgresql.ARRAY(Float))
    tierce= db.Column(postgresql.ARRAY(Float))
    qtt = db.Column(postgresql.ARRAY(Float))
    dt = db.Column(postgresql.ARRAY(Float))
    tt = db.Column(postgresql.ARRAY(Float))
    ttc = db.Column(postgresql.ARRAY(Float))
    sixup = db.Column(postgresql.ARRAY(Float))
    sixupc = db.Column(postgresql.ARRAY(Float))
    raceday_id = db.Column(db.Integer, ForeignKey('raceday.id'))

    raceday = relationship("Raceday", 
        backref=db.backref('races', lazy='dynamic'))
    __table_args__ = (UniqueConstraint('raceday_id', 'racenumber'),)
    
    def __init__(self, racenumber, racename, raceclass, racerating, racegoing,
    	racesurface, racedistance, utcracetime,
        marketorder, result, winodds, favpos, favodds, norunners, f4, tierce, qtt, dt, tt, ttc, sixup, 
        sixupc, raceday_id
        ):
        self.racenumber = racenumber
        self.racename = racename
        self.raceclass = raceclass
        self.racerating = racerating
        self.racegoing = racegoing
        self.racesurface = racesurface
        self.racedistance = racedistance
        self.utcracetime = utcracetime
        self.marketorder = marketorder
        self.result= result
        self.winodds = winodds
        self.favpos = favpos
        self.favodds = favodds
        self.norunners = norunners
        self.f4 = f4
        self.tierce = tierce
        self.qtt = qtt
        self.dt = dt
        self.tt  = tt
        self.ttc = ttc
        self.sixup = sixup
        self.sixupc = sixupc
        self.raceday_id = raceday_id
  
  ##results go in r_runner same index
class Runner(db.Model):
    __tablename__ = "runner"
    id = Column(BigInteger, primary_key = True, autoincrement = True, nullable = False) 
    horsenumber = db.Column(db.Integer)
    todaysrating = db.Column(db.Integer)
    lastwonat= db.Column(db.Integer)
    isMaiden = db.Column(db.Boolean)
    seasonstakes =db.Column(db.Float)
    draw = db.Column(db.Integer)
    isScratched = db.Column(db.Boolean)
    priority = db.Column(db.String(100))
    gear = db.Column(db.String(20))
    placing= db.Column(db.Integer)
    finish_time = db.Column(db.Float) #seconds
    marginsbehindleader = db.Column(postgresql.ARRAY(Float)) #floats
    positions = db.Column(postgresql.ARRAY(Integer)) #ints
    timelist= db.Column(postgresql.ARRAY(Float))
    scmp_runner_comment = db.Column(db.String(256))
    barriertimes = db.Column(postgresql.ARRAY(String(100)))
    jumptimes = db.Column(postgresql.ARRAY(String(100)))
    totalbarrier = db.Column(postgresql.ARRAY(Integer)) 
    totalcanter =db.Column(postgresql.ARRAY(Integer)) 
    totaljump = db.Column(postgresql.ARRAY(Integer)) 
    totalswim = db.Column(postgresql.ARRAY(Integer)) 
    
    owner_id = db.Column(db.Integer, ForeignKey('owner.id'))
    owner = relationship("Owner", 
        backref=db.backref('runners', lazy='dynamic'))

    jockey_id = db.Column(db.Integer, ForeignKey('jockey.id'))
    jockey = relationship("Jockey", 
        backref=db.backref('runners', lazy='dynamic'))

    trainer_id = db.Column(db.Integer, ForeignKey('trainer.id'))
    trainer = relationship("Trainer", 
        backref=db.backref('runners', lazy='dynamic'))

    horse_id = db.Column(db.Integer, ForeignKey('horse.id'))
    horse = relationship("Horse", 
        backref=db.backref('runners', lazy='dynamic'))

    race_id = db.Column(db.Integer, ForeignKey('race.id'))
    race = relationship("Race", 
        backref=db.backref('runners', lazy='dynamic'))

    __table_args__ = (UniqueConstraint('race_id', 'horse_id'),)

    def __init__(self, race_id, horsenumber, horse_id, jockey_id, trainer_id, owner_id,
        todaysrating, lastwonat, isMaiden, seasonstakes, draw, priority, gear,placing, finish_time,
        marginsbehindleader, positions, timelist,scmp_runner_comment, barriertimes, jumptimes,totalbarrier, totaljump, totalswim, isScratched=False,):
        self.race_id = race_id
        self.horsenumber = horsenumber
        self.horse_id = horse_id
        self.trainer_id = trainer_id
        self.jockey_id = jockey_id
        self.owner_id = owner_id
    
        self.todaysrating = todaysrating
        self.lastwonat= lastwonat
        self.isMaiden = isMaiden
        self.seasonstakes = seasonstakes
        self.draw= draw
        self.isScratched = isScratched
        self.priority = priority
        self.gear = gear
        self.placing = placing
        self.finish_time = finish_time
        self.marginsbehindleader = marginsbehindleader
        self.positions = positions
        self.timelist = timelist
        self.scmp_runner_comment = scmp_runner_comment
        self.barriertimes = barriertimes
        self.jumptimes = jumptimes
        self.totalbarrier = totalbarrier
        self.totalcanter = totalcanter
        self.totaljump = totaljump
        self.totalswim =totalswim 