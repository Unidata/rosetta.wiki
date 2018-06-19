Example Rosetta Template JSON

`{
	cfType: String,
	platform: String,
	community: String,
	// List<Integers>
	headerLineNumbers: [
		0,
		1,
		2
	],
	delimiter: String,
	// List<Attribute>
	globalMetadata [
		Attribute: {
			name: String,
			value: String,
			type: DataType
		},
		Attribute: {
			name: String,
			value: String,
			type: DataType
		}
	],
	// List<VariableInfo>
	[
		VariableInfo {
			columnId: int,
			name: String,
			// List<Attribute>
			rosettaControlMetadata [
				Attribute: {
					name: String,
					value: String,
					type: DataType
				},
				Attribute: {
					name: String,
					value: String,
					type: DataType
				}
			]
		},
		VariableInfo {
			columnId: int,
			name: String,
			rosettaControlMetadata [
				Attribute: {
					name: String,
					value: String,
					type: DataType
				},
				Attribute: {
					name: String,
					value: String,
					type: DataType
				}
			]
		},
		VariableInfo {
			columnId: int,
			name: String,
			rosettaControlMetadata [
				Attribute: {
					name: String,
					value: String,
					type: DataType
				},
				Attribute: {
					name: String,
					value: String,
					type: DataType
				}
			]
		}
	],
	templateVersion: String,
	creationDate: String,
	serverId: String,
	rosettaVersion: String,
	message: "have a nice data"
}

`