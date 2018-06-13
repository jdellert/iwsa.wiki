A very quick way to check whether IWSA is able to correctly interpret a CLDF file is to let it output the (normalized) edit distances for all word pairs in the database which are assigned to the same concept. This is very quick, because no information or sound correspondence models need to be inferred.

The way to do this is to run **de.jdellert.iwsa.ConceptLevelEditDistanceOutput** on the CLDF file:  
`$ java -cp bin de.jdellert.iwsa.ConceptLevelEditDistanceOutput northeuralex-cldf.csv` 
This should output one line of summary information about the database, followed by lines of the format `<concept> <lang1iso> <lang2iso> <lang1orth> <lang2orth> <lang1ipa> <lang2ipa> <ED> <NED>`:  
> Building database using 114 symbols for 121614 forms covering 1016 concepts across 107 languages ... done.  
> Abend::N	abk	ady	ахəылҧаз	пчыхьэ́	ɑ χ ə ɨ l p ʰ ɑ z	p t͡ʃ ə ħ a	8.0	0.8888888888888888  
> Abend::N	abk	ady	ахəлбыҽха	пчыхьэ́	ɑ χ ə l b ɨ ʈ͡ʂ ʰ χ ɑ	p t͡ʃ ə ħ a	9.0	0.9  
> Abend::N	abk	ain	ахəылҧаз	onuman	ɑ χ ə ɨ l p ʰ ɑ z	o n u m a n	9.0	1.0  
> Abend::N	abk	ain	ахəлбыҽха	onuman	ɑ χ ə l b ɨ ʈ͡ʂ ʰ χ ɑ	o n u m a n	10.0	1.0  
> Abend::N	abk	ale	ахəылҧаз	angaliking-a	ɑ χ ə ɨ l p ʰ ɑ z	a ŋ a l i k i ŋ a	9.0	1.0  
> Abend::N	abk	ale	ахəлбыҽха	angaliking-a	ɑ χ ə l b ɨ ʈ͡ʂ ʰ χ ɑ	a ŋ a l i k i ŋ a	9.0	0.9  
> Abend::N	abk	arb	ахəылҧаз	مساء	ɑ χ ə ɨ l p ʰ ɑ z	m a s a a ʔ	9.0	1.0  
> Abend::N	abk	arb	ахəлбыҽха	مساء	ɑ χ ə l b ɨ ʈ͡ʂ ʰ χ ɑ	m a s a a ʔ	10.0	1.0  