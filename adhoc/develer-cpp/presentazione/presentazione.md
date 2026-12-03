> Questo documento è stato inizialmente scritto in formato `org` di
> emacs, il file `.org` è stato poi esportato nelle versioni `.pdf` e
> `.md` allegate insieme al file `.org`, questi tre file contengono lo
> stesso testo, sono stati inserite 3 versioni del file testo in 3
> formati diversi (oltre al codice) visto che non so quale vi torna
> meglio.

# Note Iniziali

Vorrei premettere, prima di discutere il codice allegato, che lavoro, e
ho lavorato

- con molti paradigmi diversi (imperativo, funzionale, a oggetti,
  procedurale, et al.)
- con molte tecnologie diverse (diversi linguaggi, diversi framework,
  diversi target, diverso tutto)
- e in molti contesti diversi (codice per uso personale, codice per
  progetti universitari, e codice per contesti professionali o
  simil-proffessionali, quali la formula student)

Questa premessa non è a fini di curriculum, ma è invece dovuta alla
necessità di evidenziare come questi diversi paradigmi, tecnologie, e
contesti richiedono, incoraggiano, o vedono come "idiomatici" approcci
molto distanti tra di loro, se non completamente opposti gli uni agli
altri.

- un approccio idiomatico in C per la risoluzione di un problema è
  spesso punibile con l'ergastolo qualora usato in Java, ed è probabile
  che non sia neanche permesso a livello di linguaggio in Haskell o Rust
- un approccio o un workflow consigliabile per un progetto di gruppo può
  risultare inutile se non deleterio per progetti in singolo, o
  viceversa.

Date queste diverse egisenze di diversi contesti non mi sento di dire di
avere un solo modo di lavorare, programmare, o risolvere problemi, per
quanto vi siano senza dubbio delle tendenze, aspetti anche macroscopici
degli approcci che uso cambiano e devono cambiare a seconda del
contesto.

# Presentazione del Codice Allegato

Detto ciò, ho allegato 3 file `.hpp` implementanti varii pezzi di logica
interna per un progetto che sto realizzando per un esame universitario,
in quanto ritengo che offrano una panoramica sufficiente su varii
aspetti di come lavoro solitamente (per progetti personali e
universitari).

Il codice ivi presente è destinato al parsing di uno schema json
leggermente overengineerizzato da me ideato per esprimere [l
system](https://en.wikipedia.org/wiki/L-system) parametrici (e
contenenti possibile computazione più o meno arbitraria). I qui
presentati file possono essere osservati nel loro habibtat naturale al
[seguente
link](https://github.com/alonzo-bazaar/lsystems/tree/json/include) della
directory dove si trovano su github.

> **NOTA 1** : La repository è stata realizzata insieme a un collega, ma
> ci siamo spartiti abbastanza nettamente i moduli su cui lavorare, e i
> file qui presentati sono stati realizzati interamente da me (con brevi
> pezzi incollati e reinterpretati da stackoverflow, marcati da dovuti
> commenti nei file)

> **NOTA 2** : Per motivi legati anche a una propensità personale verso
> la programmazione funzionale, per questo progetto ho voluto utilizzare
> c++23, questo lo faccio presente visto che gli approcci permessi da
> c++23 sono parecchio diversi da quelli utilizzabili in c++11, che è
> quanto richiesto nell'annuncio, il codice allegato usa, tra le altre
> cose, `concept` (introdotto in c++20), `std::variant` (c++17), la
> libreria `ranges` (c++20), e non è quindi compilabile con
> `-std=c++11`.

## `result.hpp`

Per gestire i vari possibili errori durante il parsing e l'esecuzione
degli l-system codificati in json volevo qualcosa di simile alla struct
[result](https://doc.rust-lang.org/std/result/) di rust per gestire la
generazione, ricezione, e propagazione degli errori in modo più
granulare di quanto fosse comodo fare tramite eccezioni, questo anche
perché di mio sto parecchio a scrivere messaggi di errore il più
descrittivi possibile e il mio approccio nel fare ciò tornava meglio con
un simil-`Result` che con un continuo di `try-catch`.

Questo codice l'ho voluto però inserire non tanto per come ho
implementato la struct `Result`, che è un wrapper abbastanza tranquillo
intorno a una `std::variant`, ma per l'abuso di macro al quale sono
dovuto ricorrere per avere un `Result` che potessi ritornare con
`return OK(ok)` o `return ERR(err)` senza dover scrivere per intero i
tipi chilometrici tipici del c++.

    #define res_fn(name, params, ...)                           \
        struct name ## __hack {                                 \
            typedef Result<__VA_ARGS__> ret_t;                  \
            static ret_t name params ;                          \
        };                                                      \
        const std::function<name##__hack::ret_t params> name =  \
            name##__hack::name;                                 \
      name##__hack::ret_t name##__hack::name params

    #define OK ret_t::OK
    #define ERR ret_t::ERR

macro poi utilizzabile come

    // definizione funzione che ritorna result
    res_fn(my_sqrt,      // nome della funzione

           (float f),    // parametri della funzione,
                         // espressi come una normale argument list di c o c++
                         // (in quanto vengono inserita come argument list
                         // nell'espansione della macro)

           float,        // parametro S (success type) del result ritornato
           std::string)  // parametro E (error type) del result ritornato
    {
        if(f < 0)
            return ERR("cannot take square root of negative number " + std::to_string(f));
        return OK(sqrtf(f));
    }

    // utilizzo poi di un valore result ritornato
    void my_sqrt_user(float f) {
        auto sqrt_res = my_sqrt(f);
        if(sqrt_res.is_err()) {
            std::cerr<<"an error occured!\n";
            sqrt_res.log();
            return;
        }

        float sqrt_val = sqrt_res.get();
        std::cout<<"and the square root is... " << sqrt_val <<"!\n";
    }

garantisco ai gentili lettori che ci ho provato a farlo funzionare senza
questi abusi, purtroppo questa era è l'unica che funzionava mantenendo
un'interfaccia che non fosse troppo verbosa.

## `utils.hpp`

Questo file invece contiene varie funzioni di utility utilizzate
all'interno di `lsystem_json.hpp`. Contiene parecchie piccole funzioni e
macro create ai fini di non dover riscrivere un certo snippet di codice
uguale venti volte.

Questo file è come prima cosa inserito per evidenziare ulteriormente la
mia propensione verso approcci funzionali (qualora utilizzabili), ma
soprattutto perché uso queste util in modo parecchio costante
all'interno di `lsystem_json.hpp`, che è il terzo file allegato.

## `lsystem_json.hpp`

Questo file implementa (e documenta) buona parte della logica di parsing
dello schema json.

Ritengo abbastanza importante la leggibilità di codice che so che dovrò
andare a rimaneggiare quindi qua ho messo parecchi commenti anche
parecchio lunghi atti a evidenziare questo che fa, che ruolo ha, che
sintassi accetta, e quant'altro. Sono inoltre stato parecchio tempo a
scrivere messaggi di errore (questo codice fa uso massiccio di `Result`
e `res_fn`, ed è anche il motivo per cui i suddetti esistono), questo
perché durante l'utilizzo e il testing di questo codice potevano andare
male parecchie cose e mi serviva, in quanto utente e tester di questo,
sapere subito cos'è successo e da dove partire a sistemarlo.
