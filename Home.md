# Tracker czasu - projekt z inżynierii oprogramowania

To jest wiki dla uczestników projektu - aktualna dokumentacja znajduje się w [master/README.md](https://github.com/ogoras/Tracker-czasu/blob/master/README.md)

### [Wymagania projektowe (do wypełnienia)](Wymagania)

## Organizacja pracy
Umówmy się na zestaw reguł, żeby łatwiej się nam pracowało nad projektem. Jeśli komuś nie odpowiadają te reguły lub ma pomysł żeby coś ulepszyć, zgłaszać w zakładce _Issues_ albo pisać na Messengerze.

1. Do projektu używamy [Android Studio](https://developer.android.com/studio). Google ma dość rozbudowany [poradnik dla początkujących](https://developer.android.com/guide), więc nie będę w Wiki opisywał szczegółów programowania w Android Studio.
2. Jeśli dajemy uwagi do czyjegoś kodu w komentarzu w kodzie, podpisujemy się. To wygodniejsze niż sprawdzanie w historii commitów które komentarze zostały wprowadzone przez kogo.
3. Efekty pracy wrzucamy jak najczęściej na githuba, na gąłąź inną niż master. Gdyby się ktoś nie łapał w tych gałęziach polecam spojrzeć na [wykres, który pokazuje status każdej gałęzi i historię commitów](https://github.com/ogoras/Tracker-czasu/network). Częste commity pozwalają na łatwe cofnięcie się do dowolnego momentu w czasie i zabezpiecza przed utratą cennej pracy :) Kiedy jesteśmy zadowoleni z wynikami kodu (np. skończyliśmy klasę/moduł), tworzymy Pull request, żeby zmergować z masterem - na stronie internetowej w zakładce _Code_ robimy to przyciskiem _Compare & pull request_. Przy składaniu pull requesta pamiętajmy, żeby zaznaczyć _PIO_ jako projekt w prawym panelu (pokazane jest to w punkcie 6)
[[images/pull_request.png]]
Polecam [Github Desktop](https://desktop.github.com/) i zlinkować w nim lokalny folder zawierającym projekt Android Studio z tym repozytorium.
[[images/desktop.png]]
4. Każdy Pull request na gałąź master musi być zatwierdzony przez 2 osoby. Wszystkie osoby wymienione w pliku CODEOWNERS powinny dostać powiadomienie o każdym pull requeście. **NIE ZATWIERDZAJMY PULL REQUESTÓW JAK LECI!** Co najmniej przejrzeć zmiany w kodzie, a najlepiej pobrać kod z mergowanej gałęzi i przetestować u siebie. Trzymamy się porządku, żeby wszystko na gałęzi master działało.
5. Po każdym sprincie tagujemy aktualny commit jako v_sprint#, gdzie # to numer sprintu.
6. W zakładce [_Projects_](https://github.com/ogoras/Tracker-czasu/projects) w projekcie _PIO_ znajduje się tablica kanban z zadaniami do wykonania. Pull requesty oraz problemy z zakładki [_Issues_](https://github.com/ogoras/Tracker-czasu/issues) same się dodają i przenoszą w miarę rozwiązywania, resztę zadań musimy dodawać sobie sami. Niech każdy wybierze sobie kartę z zakładki _To do_ i wypełni opisane tam zadania. Podpisujemy się edytując kartę (trzy kropki -> Edit note). Można też stworzyć własne karty/kolumny, żeby zobaczyć jak to działa, jednak nie zostawiajmy tego bałaganu na czas projektu.
7. Wszelkie problemy z kodem zgłaszamy w zakładce [_Issues_](https://github.com/ogoras/Tracker-czasu/issues). Problemy opisujemy dokładnie, zamiast pisać:
    > nie działa

    Piszemy:
    > Aktualna wersja programu nie uruchamia się poprawnie na moim telefonie. Nie ma obrazu, tylko czarny ekran. Dźwięk również nie działa, kliknięcie w wiszące powiadomienie aplikacji nic nie daje. Poprzednia wersja działała bez zastrzeżeń.

   Pamiętajmy, żeby przy zgłaszaniu w prawym panelu wybrać projekt _PIO_, bo inaczej problem nie doda się do kanbana. 
[[images/projects.png]]
Pozostałe elementy w prawym panelu opcjonalnie. Można dodawać screeny, linkować pliki, fragmenty kodu, etc.