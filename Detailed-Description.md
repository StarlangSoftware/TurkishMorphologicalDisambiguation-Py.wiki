+ [Creating MorphologicalDisambiguator](#creating-morphologicaldisambiguator)
+ [Training MorphologicalDisambiguator](#training-morphologicaldisambiguator)
+ [Sentence Disambiguation](#sentence-disambiguation)

## Creating MorphologicalDisambiguator 

MorphologicalDisambiguator provides Turkish morphological disambiguation. There are possible disambiguation techniques. Depending on the technique used, disambiguator can be instantiated as follows:

* Using `RootFirstDisambiguation`, Var olan analizlerden sadece kökü seçen

        morphologicalDisambiguator = RootFirstDisambiguation()

* Using `LongestRootFirstDisambiguation`, Var olan analizlerden önce kökü en çok geçen kökü kullanarak seçen

        morphologicalDisambiguator = LongestRootFirstDisambiguation()

* Using `HmmDisambiguation`, Var olan analizlerden Hmm tabanlı bir algoritma ile analizi seçen
        
        morphologicalDisambiguator = HmmDisambiguation()

* Using `DummyDisambiguation`, Var olan analizlerden rasgele birini seçen 
     
        morphologicalDisambiguator = DummyDisambiguation()
    

## Training MorphologicalDisambiguator

To train the disambiguator, an instance of `DisambiguationCorpus` object is needed. This can be instantiated and the disambiguator can be trained and saved as follows:

    corpus = DisambiguationCorpus("penn_treebank.txt")
    morphologicalDisambiguator.train(corpus)
    morphologicalDisambiguator.saveModel()
    
      
## Sentence Disambiguation

To disambiguate a sentence, a `FsmMorphologicalAnalyzer` instance is required. This can be created as below, further information can be found [here](https://github.com/starlangsoftware/MorphologicalAnalysis/blob/master/README.md#creating-fsmmorphologicalanalyzer).

    fsm = FsmMorphologicalAnalyzer()
    
A sentence can be disambiguated as follows: 
    
    sentence = Sentence("Yarın doktora gidecekler")
    fsmParseList = fsm.robustMorphologicalAnalysis(sentence)
    print("All parses\n")
    print("--------------------------\n")
    for i in range(len(fsmParseList)):
        print(fsmParseList[i])
    candidateParses = morphologicalDisambiguator.disambiguate(fsmParseList)
    print("Parses after disambiguation\n")
    print("--------------------------"\n)
    for i in range(candidateParses.size()):
        print(candidateParses.get(i) + "\n")

Output

    
    All parses
    --------------------------
    yar+NOUN+A3SG+P2SG+NOM
    yar+NOUN+A3SG+PNON+GEN
    yar+VERB+POS+IMP+A2PL
    yarı+NOUN+A3SG+P2SG+NOM
    yarın+NOUN+A3SG+PNON+NOM
    
    doktor+NOUN+A3SG+PNON+DAT
    doktora+NOUN+A3SG+PNON+NOM
    
    git+VERB+POS+FUT+A3PL
    git+VERB+POS^DB+NOUN+FUTPART+A3PL+PNON+NOM
    
    Parses after disambiguation
    --------------------------
    yarın+NOUN+A3SG+PNON+NOM
    doktor+NOUN+A3SG+PNON+DAT
    git+VERB+POS+FUT+A3PL
