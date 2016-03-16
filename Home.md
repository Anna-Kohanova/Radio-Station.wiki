Welcome to the Radio-Station wiki!

1)	package musicCollection (музыкальная коллекция):
package data: 
•	Создание Class Song 
•	Fields: название String title, исполнитель String artist, альбом String album, год int year, массив тегов ArrayList <String> tag array, количество воспроизведений int playbacks, даты воспроизведения ArrayList<Date> playdate, рейтинг double rating

Methods: override ToString() – for output

•	Создание Class PlayList 
Fields: ArrayList<Song> songs.
Methods: addSong(), deleteSong(), editSongInfo() 

package sortUtils:
•	Создание Class Sorting – сортировка по критерию
package searchUtils:
•	Создание Class Searching – поиск по критерию

2) Package fileUtils. Класс для чтения/записи плейлиста в JSON-файл – JSONFileReader, JSONFileWriter.
3) Package Statistics. Класс для ведения статистики – Class Statistics: 
•	Вывод статистики в виде таблицы с возможностью сортировки по критериям (по количеству воспроизведений, недавно воспроизведенные (по дате), по рейтингу)
4) Плеер – модуль для mp3 проигрывания.
5) Канал, по которому поступают заявки от пользователей. (В виде формы для заполнения полей – например название определенной песни, или имя исполнителя, или песни по году, по тегам)
6) Интерфейс для диджея – возможность формирования плейлиста на день с учетом запросов пользователей (отбор по критериям), просмотр статистики.

