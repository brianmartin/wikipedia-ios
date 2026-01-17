# Liquid Glass Upgrade Punchlist (Non-Standard UI Components)

Inventory of custom UI components that likely need review for Liquid Glass
upgrade behavior. This list is based on a code scan (not runtime inspection).

## Custom base UI architecture
- WMFComponents/Sources/WMFComponents/Base/Component Base Classes/WMFComponentView.swift
- WMFComponents/Sources/WMFComponents/Base/Component Base Classes/WMFComponentViewController.swift
- WMFComponents/Sources/WMFComponents/Base/Component Base Classes/WMFComponentNavigationController.swift
- Wikipedia/Code/ThemeableViewController.swift

## Custom controls and views
- WMF Framework/WMFSparklineView.swift
- WMF Framework/TimelineView.swift
- WMF Framework/ActionButton.swift
- WMF Framework/SetupButton.swift
- WMF Framework/SetupView.swift
- Wikipedia/Code/AlignedImageButton.swift
- Wikipedia/Code/RoundedCornerView.swift
- Wikipedia/Code/PassthroughView.swift
- Wikipedia/Code/GroupedAccessibilityView.swift
- Wikipedia/Code/ScrollViewGradientView.swift
- Wikipedia/Code/WMFImageGalleryGradientViews.swift
- Wikipedia/Code/WMFReferencePageBackgroundView.swift
- Wikipedia/Code/FocusNavigationView.swift
- Wikipedia/Code/WMFAuthLinkLabel.swift
- Wikipedia/Code/LicenseView.swift
- Wikipedia/Code/ProminentSwitch.swift
- Wikipedia/Code/RoundedImageView.swift
- Wikipedia/Code/WMFAuthButton.swift

## Custom collection/table cells and headers
- WMF Framework/ExploreCardCollectionViewCell.swift (CardBackgroundView)
- Wikipedia/Code/CollectionViewCell.swift
- Wikipedia/Code/NewsCollectionViewHeader.swift
- Wikipedia/Code/TableOfContentsCell.swift
- Wikipedia/Code/TableOfContentsHeader.swift
- Wikipedia/Code/DiffHeaderView.swift (DiffHeaderContentView)
- Wikipedia/Code/DiffHeaderExtendedView.swift
- Wikipedia/Code/DiffListChangeCell.swift
- Wikipedia/Code/DiffListContextCell.swift
- Wikipedia/Code/DiffListUneditedCell.swift
- Wikipedia/Code/DiffToolbarView.swift
- Wikipedia/Code/PageHistoryCountsView.swift
- Wikipedia/Code/PageHistoryFilterCountCollectionViewCell.swift
- Wikipedia/Code/ReadingListDetailHeaderView.swift
- Wikipedia/Code/TalkPageCell.swift
- Wikipedia/Code/TalkPageHeaderView.swift
- Wikipedia/Code/NotificationsCenterCell.swift
- Wikipedia/Code/NotificationsCenterDetailHeaderCell.swift
- Wikipedia/Code/NotificationsCenterDetailContentCell.swift
- Wikipedia/Code/NotificationsCenterDetailActionCell.swift
- Wikipedia/Code/OnThisDayViewControllerHeader.swift
- Wikipedia/Code/OnThisDayViewController.swift (OnThisDayViewControllerBlankHeader)

## Custom panels, overlays, and modal UI
- Wikipedia/Code/WMFReferencePanelViewController.swift
- Wikipedia/Code/WMFReferencePageBackgroundView.swift
- Wikipedia/Code/ArticlePopoverViewController.swift
- Wikipedia/Code/PreviewWebViewContainer.swift
- Wikipedia/Code/ScrollableEducationPanelViewController.swift
- Wikipedia/Code/WMFWelcomeAnimationView.swift
- Wikipedia/Code/WelcomeAnimationView.swift (AnimatedImageView)
- Wikipedia/Code/WelcomeContainerViewController.swift
- Wikipedia/Code/WelcomePanelViewController.swift
- Wikipedia/Code/WelcomePanelLabelContentViewController.swift
- Wikipedia/Code/WelcomePageViewController.swift
- Wikipedia/Code/WMFWelcomePageViewController.swift
- Wikipedia/Code/DescriptionWelcomePageViewController.swift
- Wikipedia/Code/DescriptionWelcomeContainerViewController.swift
- Wikipedia/Code/DescriptionWelcomePanelViewController.swift
- Wikipedia/Code/DescriptionWelcomeInitialViewController.swift
- Wikipedia/Code/DescriptionWelcomeContentsViewController.swift
- Wikipedia/Code/DescriptionWelcomeImageViewController.swift

## Custom editors, toolbars, and settings UI
- WMF Framework/BatchEditToolbarViewController.swift
- Wikipedia/Code/EditorViewController.swift
- Wikipedia/Code/EditSummaryViewController.swift
- Wikipedia/Code/EditorNavigationItemController.swift
- Wikipedia/Code/ReadingThemesControlsViewController.swift
- Wikipedia/Code/FontSizeSliderViewController.swift
- Wikipedia/Code/InsertMediaSettingsButtonView.swift
- Wikipedia/Code/InsertMediaSettingsImageView.swift
- Wikipedia/Code/InsertMediaSettingsTextTableViewCell.swift
- Wikipedia/Code/InsertMediaImageInfoView.swift
- Wikipedia/Code/InsertMediaCustomImageSizeSettingTableViewCell.swift

## Custom navigation and layout controllers
- Wikipedia/Code/WMFScrollViewController.swift
- Wikipedia/Code/SearchBarExtendedViewController.swift
- Wikipedia/Code/TableOfContentsViewController.swift
- Wikipedia/Code/TableOfContentsPresentationController.swift
- Wikipedia/Code/PlacesViewController.swift (PlaceSearchEmptySearchOverlayView)
- Wikipedia/Code/ExploreCardViewController.swift

## Custom drawing, gradients, blur, and shape layers
- WMF Framework/WMFSparklineView.swift (CAShapeLayer, CAGradientLayer)
- WMF Framework/TimelineView.swift (draw, CAShapeLayer)
- WMF Framework/Theme.swift (blurEffectStyle)
- Wikipedia/Code/WMFGradientView.h
- Wikipedia/Code/WMFGradientView.m
- Wikipedia/Code/SetupGradientView.swift
- Wikipedia/Code/WMFImageGalleryGradientViews.swift
- Wikipedia/Code/ScrollViewGradientView.swift
- Wikipedia/Code/WMFReferencePageBackgroundView.swift (draw)
- Wikipedia/Code/WMFCompassView.m (drawRect)
- Wikipedia/Code/WMFEmptyView.m (CAShapeLayer)
- Wikipedia/Code/UserLocationAnnotationView.swift (CAShapeLayer)
- Wikipedia/Code/ArticleRightAlignedImageCollectionViewCell.swift (shadowPath)

## SwiftUI component surfaces (rounded rects, custom styling)
- WMFComponents/Sources/WMFComponents/Components/Activity Tab/WMFActivityTabView.swift
- WMFComponents/Sources/WMFComponents/Components/Activity Tab/WMFActivityTabInfoCardView.swift
- WMFComponents/Sources/WMFComponents/Components/Activity Tab/WMFImpactViews.swift
- WMFComponents/Sources/WMFComponents/Components/Watchlist/WMFWatchlistView.swift
- WMFComponents/Sources/WMFComponents/Components/ArticlePreview/WMFArticlePreviewView.swift
- WMFComponents/Sources/WMFComponents/Components/Shared/Survey/WMFSurveyView.swift
- WMFComponents/Sources/WMFComponents/Components/Shared/Feature Announcement/WMFFeatureAnnouncementView.swift
- WMFComponents/Sources/WMFComponents/Components/Shared/WMFRoundedRectIconView.swift
- WMFComponents/Sources/WMFComponents/Components/Shared/Buttons/WMFSmallButton.swift
- WMFComponents/Sources/WMFComponents/Components/Shared/Buttons/WMFLargeButton.swift
- WMFComponents/Sources/WMFComponents/Components/Shared/Buttons/WMFLargeButtonLoading.swift
- WMFComponents/Sources/WMFComponents/Components/Shared/Buttons/WMFSmallSwiftUIMenuButton.swift
- WMFComponents/Sources/WMFComponents/Components/Shared/Buttons/WMFPriceButton.swift
- WMFComponents/Sources/WMFComponents/Components/Shared/Page/WMFAsyncPageRow.swift
- WMFComponents/Sources/WMFComponents/Components/Shared/Page/WMFPageRow.swift
- WMFComponents/Sources/WMFComponents/Components/Shared/WMFPriceTextField.swift
- WMFComponents/Sources/WMFComponents/Components/Article Tabs/WMFArticleTabsView.swift
- WMFComponents/Sources/WMFComponents/Components/Profile/WMFProfileView.swift
- WMFComponents/Sources/WMFComponents/Components/Year in Review/Views/Shareable Slide Views/WMFYearInReviewSlideMostReadDateV3ShareableView.swift
- WMFComponents/Sources/WMFComponents/Components/Year in Review/Views/Shareable Slide Views/WMFYearInReviewSlideStandardShareableView.swift
- WMFComponents/Sources/WMFComponents/Components/Year in Review/Views/Shareable Slide Views/WMFYearInReviewSlideLocationShareableView.swift

## Third-party UI components
- Wikipedia/Third Party Code/SWStepSlider/SWStepSlider.swift
- Wikipedia/Third Party Code/NYTPhotoViewer/NYTPhotoCaptionView.m
- Wikipedia/Third Party Code/NYTPhotoViewer/NYTPhotoTransitionAnimator.m
- Wikipedia/Third Party Code/RMessage/RMessageView.m
