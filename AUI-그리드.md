# # 데이터와 콤보박스에 있는 데이터가 같으면 그걸로 자동 선택되도록 하는 코드
# # http://www.auisoft.net/board/bbs/board.php?bo_table=client&wr_id=3070&sfl=wr_subject%7C%7Cwr_content&stx=%EC%BD%A4%EB%B3%B4&sop=and

# # ex)
# # AUIGrid.bind(myGridID, "cellEditEndBefore", function(event) {
# #        if( event.value 가 기존 리스트의 값인지 조사 ) {
# #             return event.value; // 맞는 경우 적용
# #        }
# #        return event.oldValue; // 기존 리스트의 값이 아닌 경우 에디팅 적용
# # });

# # ========================================================================================================
# # 콤보박스

# # http://www.auisoft.net/demo/auigrid/editRenderer_combobox.html?ercbx&theme=default

# # dataField : "position",
# # 		headerText : "직급",
# # 		width: 140,
# # 		editRenderer : {
# # 			type : "ComboBoxRenderer",
# # 			showEditorBtnOver : true, // 마우스 오버 시 에디터버턴 보이기
# # 			list : posList
# # 		}
# # ========================================================================================================

# # 템플릿 렌더러

# # http://www.auisoft.net/demo/auigrid/renderer_html_template2.html?rhtml2&theme=default

# # // HTML 형식을 스트링으로 작성해서 반환하면 그대로 그리드의 셀로 출력됩니다.
# # labelFunction : function (rowIndex, columnIndex, value, headerText, item ) { // HTML 템플릿 작성
# # 	var template = '<div class="my_div">';	
# # 	template += '<span class="my_div_text_box">' + value + '</span>';
# # 	template += '<span class="my_div_btn" onclick="javascript:myApplyBtnClick(' + rowIndex + ', event);">적용</span>';
# # 	template += '<span class="my_div_btn2" onclick="javascript:myPopupBtnClick(' + rowIndex + ', event);">팝업</span>';
# # 	template += '</div>';
# # 	return template; // HTML 형식의 스트링
# # }
