Welcome to the encryption wiki!
private void extractSegments(List mapped) {
		for (Object object : mapped) {
			LinkedHashMap<String, ArrayList<LinkedHashMap<String, ArrayList<LinkedHashMap<String, Object>>>>> mapO = (LinkedHashMap) object;
			for (String orgKey : mapO.keySet()) {
				ArrayList<LinkedHashMap<String, ArrayList<LinkedHashMap<String, Object>>>> linkedHashMaps = mapO
						.get(orgKey);
				for (LinkedHashMap<String, ArrayList<LinkedHashMap<String, Object>>> lm : linkedHashMaps) {
					for (String keyp : lm.keySet()) {
						ArrayList<LinkedHashMap<String, Object>> paramVals = lm.get(keyp);
						for (LinkedHashMap<String, Object> paramVal : paramVals) {
							for (String pmv : paramVal.keySet()) {
								String masterKey = orgKey + keyp + pmv;
								System.out.println(masterKey);
								Object object2 = paramVal.get(pmv);
								System.out.println(object2.toString());

							}
						}
					}
				}
			}
		}
	}