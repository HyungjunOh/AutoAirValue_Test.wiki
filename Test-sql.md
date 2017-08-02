CREATE TABLE stationlist (
	station_code int(10),
	station_name varchar(32) NOT NULL,
	station_x double NOT NULL,
	station_y double NOT NULL,
	PRIMARY KEY (station_code)
)DEFAULT CHARSET=utf8;

ENGINE=InnoDB

SELECT * FROM stationlist;

DELETE FROM airvalue;

INSERT INTO stationlist
VALUES (0, '테스트', 111.111, 222.222222);

CREATE TABLE airvalue (
	station_name varchar(32) NOT NULL,
	dateTime DATETIME NOT NULL,
	khaiGrade integer(2),
	khaiValue integer(4),
	pm10Grade integer(2),
	pm10Value double,
	pm25Grade integer(2),
	pm25Value double,
	no2Grade integer(2),
	no2Value double,
	o3Grade integer(2),
	o3Value double,
	coGrade integer(2),
	coValue double,
	so2Grade integer(2),
	so2Value double,
	PRIMARY KEY (station_name, dateTime)
)DEFAULT CHARSET=utf8;