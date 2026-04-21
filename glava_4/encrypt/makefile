encrypt.o: encrypt.c encrypt.h
	gcc -c encrypt.c -o encrypt.o

message_hider.o: message_hider.c encrypt.h
	gcc -c message_hider.c -o message_hider.o

encrypt: encrypt.o message_hider.o
	gcc encrypt.o message_hider.o -o encrypt