feature | C request | S response/notification | flutter | objc | swift | java | javascript | dotNet | comment
---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ----
登入 | session/open | session/opened | Client#open | Client#open | Client#open | IMClient#open | Realtime.createIMClient | xxx | -
登出 | session/close | session/closed | Client#close | Client#close | Client#close | IMClient#close | IMClient#close | xxx | -
登出通知 | - | session/closed | onClose | client:didOfflineWithError: | client(_:event:sessionDidClose(error)) | xxx | xxx | xxx | -
刷新 session token | session/refresh | session/refreshed | - | - | - | - | - | - | SDK 内部支持，不对外公开
创建会话 | conv/start | conv/started | Client#createConversation | Client#createConversation | Client#createConversation | IMClient#createConversation | IMClient#createConversation | xxx | -
会话加入成员 | conv/add | conv/added | Conversation#join / Conversation#addMembers | Conversation#join / Conversation#addMembers | Conversation#join / Conversation#add(members) | Conversation#join / Conversation#addMembers | Conversation#join / Conversation#add | xxx | -
加入会话通知 | - | conv/joined | onInvited | conversation:invitedByClientId: | client(_:conversation:event:joined) | onInvited(client, conv, operator) | INVITED | xxx | -
(其它)成员加入会话通知 | - | conv/members-joined | onMemberJoined | conversation:membersAdded:byClientId: | client(_:conversation:event:membersJoined) | onMemberJoined(client, conv, members) | MEMBERS_JOINED | xxx | -
会话移除成员 | conv/remove | conv/removed | Conversation#quit / Conversation#removeMembers | Conversation#quit / Conversation#removeMembers | Conversation#leave / Conversation#remove(members) | Conversation#quit / Conversation#kickMembers | Conversation#quit / Conversation#remove | xxx | -
离开会话通知 | - | conv/left | onKicked | conversation:kickedByClientId: | client(_:conversation:event:left) | onKicked(client, conv, operator) | KICKED | xxx | -
(其它)成员离开会话通知 | - | conv/members-left | onMembersLeft | conversation:membersRemoved:byClientId: | client(_:conversation:event:membersLeft) | onMemberLeft(client, conv, members) | MEMBERS_LEFT | xxx | -
查询会话 | conv/query | conv/results | ConversationQuery#findConversations | ConversationQuery#findConversations | ConversationQuery#findConversations | ConversationQuery#find | ConversationQuery#find | xxx | -
获取会话人数，或暂态会话在线人数 | conv/count | conv/results | xxx | Conversation#countMembers | Conversation#countMembers | Conversation#getMemberCount | Conversation#count / ChatRoom#count | xxx | -
获取暂态会话成员 | conv/members | conv/results | xxx | Not Support | ChatRoom#getOnlineMembers | Not Support | Not Support | xxx | -
查询是否是会话成员，或订阅了会话 | conv/is-member | conv/is-member | xxx | Not Support | ServiceConversation#checkSubscription | Not Support | xxx | xxx | -
修改会话数据 | conv/update | conv/updated | xxx | Conversation#update | Conversation#update(attribution) | Conversation#updateInfoInBackground | xxx | xxx | -
会话数据修改通知 | - | conv/updated | xxx | conversation:didUpdateAt:byClientId:updatedData: | client(_:conversation:event:dataUpdated) | onInfoChanged(client, conv, attr, operator) | xxx | xxx | -
更新成员的会话属性 | conv/member-info-update | conv/member-info-updated | xxx | Conversation#updateMemberRole | Conversation#update(role) | Conversation#updateMemberRole | Conversation#updateMemberRole | xxx | -
成员的会话属性更新通知 | - | conv/member-info-updated | xxx | conversation:didMemberInfoUpdateBy:memberId:role: | client(_:conversation:event:memberInfoChanged) | onMemberInfoUpdated(client, conv, memberInfo, attr, operator) | MEMBER_INFO_UPDATED | xxx | -
关闭会话的离线推送通知 | conv/mute | conv/updated | xxx | Conversation#mute | Conversation#mute | Conversation#mute | Conversation#mute | xxx | -
开启会话的离线推送通知 | conv/unmute | conv/updated | xxx | Conversation#unmute | Conversation#unmute | Conversation#unmute | Conversation#unmute | xxx | -
查询会话中成员接收消息状态 | conv/max-read | conv/max-read | xxx | Conversation#fetchReceiptTimestamps | Conversation#getMessageReceiptFlag | Conversation#fetchReceiptTimestamps | Conversation#fetchReceiptTimestamps | xxx | -
发送消息 | direct | ack | xxx | Conversation#sendMessage | Conversation#send(message) | Conversation#sendMessage | Conversation#send | xxx | -
消息通知 | - | direct | xxx | conversation:didReceiveCommonMessage: / conversation:didReceiveTypedMessage: | client(_:conversation:event:(message:received)) | onMessage(msg, conv, client) | MESSAGE | xxx | -
消息回执通知 | - | rcp | xxx | conversation:didUpdateForKey:(LastReadAt, LastDeliveredAt) | client(_:conversation:event:(message:delivered, read)) | onMessageReceipt(msg, operator, conv, client) onLastDeliveredAtUpdated(client, conv) onLastReadAtUpdated(client, conv) | LAST_DELIVERED_AT_UPDATE/LAST_READ_AT_UPDATE | xxx | java: 通知里面无 read 标记，表示消息被接收，会同时触发 onMessageReceipt 和 onLastDeliveredAtUpdated 回调，通知里面有 read 标记，会触发 onLastReadAtUpdated 回调
未读消息通知 | - | unread | xxx | conversation:didUpdateForKey:(UnreadMessagesCount) | client(_:conversation:event:unreadMessageCountUpdated) | onUnreadMessagesCountUpdated(client, conv) | (IMClient)UNREAD_MESSAGES_COUNT_UPDATE | xxx | -
客户端清除未读通知 | read | - | xxx | Conversation#read | Conversation#read | Conversation#read | Conversation#read | xxx | -
查询历史消息 | logs | logs | xxx | Conversation#queryMessages | Conversation#queryMessage | Conversation#queryMessages | Conversation#queryMessages/Conversation#createMessagesIterator | xxx | -
修改与撤回消息 | patch/modify | patch/modified | xxx | Conversation#recallMessage / Conversation#updateMessage | Conversation#recall(message) / Conversation#update(oldMessage) | Conversation#recallMessage / Conversation#updateMessage | Conversation#recall/Conversation#update | xxx | -
消息修改与撤回通知 | - | patch/modified | xxx | conversation:messageHasBeenUpdated: | client(_:conversation:event:(message:updated)) | onMessageUpdated / onMessageRecalled | MESSAGE_RECALL/MESSAGE_UPDATE | xxx | -
把成员加入到会话黑名单 | blacklist/block | blacklist/blocked | xxx | Conversation#blockMembers | Conversation#block(members) | Conversation#blockMembers(members) | xxx | xxx | -
被拉黑通知 | - | conv/blocked | xxx | conversation:didBlockBy: | client(_:conversation:event:blocked) | onBlocked(client, conv, operator) | xxx | xxx | -
(其它)成员被拉黑通知 | - | conv/members-blocked | xxx | conversation:didMembersBlockBy:memberIds: | client(_:conversation:event:membersBlocked) | onMemberBlocked(client, conv, members, operator) | xxx | xxx | -
把成员从会话黑名单移除 | blacklist/unblock | blacklist/unblocked | xxx | Conversation#unblockMembers | Conversation#unblock(members) | Conversation#unblockMembers(members) | xxx | xxx | -
解除拉黑通知 | - | conv/unblocked | xxx | conversation:didUnblockBy: | client(_:conversation:event:unblocked) | onUnblocked(client, conv, operator) | xxx | xxx | -
(其它)成员解除拉黑通知 | - | conv/members-unblocked | xxx | conversation:didMembersUnblockBy:memberIds: | client(_:conversation:event:membersUnblocked) | onMemberUnblocked(client, conv, members, operator) | xxx | xxx | -
查询会话黑名单 | blacklist/query | blacklist/query-result | xxx | Conversation#queryBlockedMembers | Conversation#getBlockedMembers | Conversation#queryBlockedMembers(offset, limit) | xxx | xxx | -
校验黑名单 | blacklist/check-block | blacklist/check-result | xxx | Not Support | Conversation#checkBlocking | Not Support | xxx | xxx | -
对会话成员禁言 | conv/add-shutup | conv/shutup-added | xxx | Conversation#muteMembers | Conversation#mute(members) | Conversation#muteMembers(members) | xxx | xxx | -
被禁言通知 | - | conv/shutuped | xxx | conversation:didMuteBy: | client(_:conversation:event:muted) | onMuted(client, conv, operator) | xxx | xxx | -
(其它)成员禁言通知 | - | conv/members-shutuped | xxx | conversation:didMembersMuteBy:memberIds: | client(_:conversation:event:membersMuted) | onMemberMuted(client, conv, members, operator) | xxx | xxx | -
对会话成员取消禁言 | conv/remove-shutup | conv/shutup-removed | xxx | Conversation#unmuteMembers | Conversation#unmute(members) | Conversation#unmuteMembers | xxx | xxx | -
取消禁言通知 | - | conv/unshutuped | xxx | conversation:didUnmuteBy: | client(_:conversation:event:unmuted) | onUnmuted(client, conv, operator) | xxx | xxx | -
(其它)成员取消禁言通知 | - | conv/members-unshutuped | xxx | conversation:didMembersUnmuteBy:memberIds: | client(_:conversation:event:membersUnmuted) | onMemberUnmuted(client, conv, members, operator) | xxx | xxx | -
查询会话禁言列表 | conv/query-shutup | conv/shutup-result | xxx | Conversation#queryMutedMembers | Conversation#getMutedMembers | Conversation#queryMutedMembers(offset, limit) | xxx | xxx | -
校验禁言 | conv/check-shutup | conv/check-result | xxx | Not Support | Conversation#checkMuting | Not Support | xxx | xxx | -
主动驱离 | - | goaway | - | - | - | - | - | - | SDK 内部支持，不对外公开
