### 1. Properties
  
	Properties
	.List<Property> Properties
	.string Name
	.string Value
  
This is some info about the grammar (metadata, if you will). Some of those properties have some effect on the parser, and others don't.
  
### 2. TableCounts
	
	TableCounts
	.int SymbolTableCount
	.int CharsetTableCount
	.int ProductionTableCount
	.int DfaTableCount
	.int LrStatesTableCount
	.int GroupTableCount
  
TableCounts are used in the original loading process to allocate arrays of given sizes, and are of no further concern. TableCounts are in the grammar table file (.cgt), but are not in the grammar table classes. I have preserved them in a class, though.
  
### 3. InitialStates
	
	InitialStates
	.int DfaInitialState
	.int LrInitialState
  
InitialStates are used in the original loading process to set the initial states of the LRStates.InitialState and DFStates.InitialState when loading grammar, and are of no further concern. InitialStates are in the grammar table file (.cgt), but are not in the grammar table classes. I have preserved them in a class, though.
  
### 4. CharacterSetList
	
	CharacterSetList
	.List<CharacterSet> Sets
	.List<CharacterRange> Ranges
  
	CharacterRange
	.int Start
	.int End

The CharacterSetList is a list of CharacterSet, and each CharacterSet is a list of CharacterRange. 
	
MOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOAR
	
	
	5. SymbolList
	
		SymbolList
			.List<Symbol> Symbols
				.string Name
				.SymbolType Type
				.Group Group
		
		SymbolType
			.Nonterminal
			.Content
			.Noise
			.End
			.GroupStart
			.GroupEnd
			.Error
		
	Those are the symbols - it is pretty much self explanatory.
	Symbols that are terminals are described with regular expressions in the grammar and 
	are of type SymbolType.Content, and those that are nonterminals are described with
	Bakhus-Naur forms. Noise symbols represent comments and are entirely skipped. End 
	refers to EOF (End Of File) symbol, that is returned when the end of the source file 
	is reached.
	
	GroupStart and GroupEnd symbols ...
	MOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOAR
	MOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOAR
	MOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOAR
	
	
	
	6. GroupList
	
		GroupList
			.List<Group> Groups
				.string Name
				.List<int> Nesting
				
				.Symbol Container
				.Symbol Start
				.Symbol End

				.GroupAdvanceMode Advance
				.GroupEndingMode Ending
		
		GroupAdvanceMode
			.Token
			.Character
		
		GroupEndingMode
			.Open
			.Closed
	
	MOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOAR
	MOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOAR
	MOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOAR
	
	
	
	7. ProductionList
		
		ProductionList
			.List<Production> Productions
				.Symbol Head
				.SymbolList Handle
	
	Like Symbols, productions are pretty much self explanatory. The Head is the
	Symbol at the left hand side of the production, and the Handle stores the
	symbols at the right hand side of the production.
	
	
	
	8. FAStateList

		FAStateList
			.Symbol ErrorSymbol
			.int InitialState
			.List<FAState> States
				.Symbol Accept
				.FAEdgeList Edges
					.List<FAEdge> Edges
						.int Target
						.CharacterSet Characters

		MOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOAR
		MOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOAR
		MOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOARMOAR



	8. LRStateList
	
		LRStateList
			.int InitialState
			.List<LRState> States
				.List<LRAction> Actions
					.Symbol Symbol
					.int Value
					.LRActionType Type
		
		LRActionType
			.Shift
			.Reduce
			.Goto
			.Accept
			.Error
	
	
	Consider the code below:
	
	1	_CurrentLALR = LRStateList.InitialState;
	2	LRState lRState = LRStateList[_CurrentLALR];
	3	LRAction lRAction = lRState[token.Symbol];
	
	There is a int variable "_CurrentLALR" in the parser that keeps the state index
	the parser is in at any given moment, and it is set to InitialState before parsing 
	a file (1). We can get the curent state by using that variable (2), from where we
	get the appropriate action, by using the symbol being parsed (3).

	An LRAction is an object that describes a change of the state of the parser that
	need to be done - or an action that need to be taken, if you will. More on that in
	chapter "? THE PARSER", but it is worth mentioning that Goto Actions are not used 
	anywhere in the code.